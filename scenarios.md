# Cloud WAN Routing Policy Simulator — Part 2

## Overview

This simulator demonstrates three real-world AWS Cloud WAN routing policy scenarios from the blog post *"AWS Cloud WAN Routing Policy: Real-World Global Network Scenarios – Part 2"*. These patterns solve common routing challenges in hybrid and multi-site environments using BGP community tagging, local preference steering, and AS-path replacement.

**Policy Version:** 2025.11 (required for routing policies)

---

## Architecture

### Segments
| Segment | Purpose | Edge Locations |
|---------|---------|---------------|
| **production** | VPC attachments + TGW route table attachment | us-east-1, us-west-2, eu-central-1, ap-southeast-1, ap-southeast-2 |
| **hybrid** | DX Gateway and VPN attachments for on-premises | us-east-1, us-west-2, eu-central-1, ap-southeast-1, ap-southeast-2 |

### Core Network Edges (CNEs)
| Region | ASN |
|--------|-----|
| us-east-1 | 64512 |
| eu-central-1 | 64514 |
| ap-southeast-1 | 64515 |

---

## Scenario 1: Controlling Route Propagation from Transit Gateway

**Region:** ap-southeast-2  
**Problem:** When TGW is attached to Cloud WAN, on-premises DCs receive duplicate routes — one set directly from TGW, another from Cloud WAN re-advertising TGW routes over Direct Connect.

### Topology
```
VPC-Prod-AU ─────┐
VPC-TGW-Legacy ──┤── Production Segment
                 │
TGW (ap-southeast-2) ──[TGW route table attachment, label: TgwInbound]──→ Production Segment
       │
       └── DX ──→ Equinix SY3 ──→ DC1-S3 (on-prem)

DXGW-Hybrid-AU ──[DX attachment]──→ Hybrid Segment
       │
       └── DX ──→ Equinix SY3 ──→ DC1-S3 (on-prem)
```

### Routing Policies
1. **tagTgwRoutes** (inbound on TGW attachment): Tags all routes from TGW with community `65000:1`
2. **filterRoutesToHybrid** (outbound on prod→hybrid share): Drops routes with community `65000:1`

### Effect
- TGW routes enter production segment tagged with `65000:1`
- When production shares to hybrid, tagged routes are filtered (dropped)
- On-prem only receives routes from TGW directly (not duplicated via Cloud WAN)
- Cloud WAN VPC routes still propagate normally to hybrid → on-prem via DXGW

---

## Scenario 2: Multi-DC Path Selection with Local Preference

**Regions:** us-east-1 (DC1), eu-central-1 (DC2), ap-southeast-1 (DC3)  
**Problem:** Same prefixes advertised from all DCs for resiliency, but without preference Cloud WAN can route to wrong DC.

### Topology
```
DC1 (Ashburn) ── 10.1.0.0/16 owner ── DXGW-65010 ──→ Hybrid Segment
DC2 (Frankfurt) ── 10.2.0.0/16 owner ── DXGW-65011 ──→ Hybrid Segment
DC3 (Singapore) ── 10.3.0.0/16 owner ── DXGW-65012 ──→ Hybrid Segment

All 3 DCs advertise ALL 3 prefixes (resiliency via MPLS backbone)
```

### Path Preference Matrix
| Prefix | 1st (LP 300) | 2nd (LP 200) | 3rd (LP 100) |
|--------|-------------|-------------|-------------|
| DC1: 10.1.0.0/16 | DXGW 65010 | DXGW 65011 | DXGW 65012 |
| DC2: 10.2.0.0/16 | DXGW 65011 | DXGW 65012 | DXGW 65010 |
| DC3: 10.3.0.0/16 | DXGW 65012 | DXGW 65011 | DXGW 65010 |

### Routing Policies
- **pathPreferenceDxgw65010** (inbound, label: `dxgw65010inbound`): LP 300 for dc1Prefixes, LP 100 for dc2/dc3
- **pathPreferenceDxgw65011** (inbound, label: `dxgw65011inbound`): LP 300 for dc2Prefixes, LP 200 for dc1/dc3
- **pathPreferenceDxgw65012** (inbound, label: `dxgw65012inbound`): LP 300 for dc3Prefixes, LP 200 for dc2, LP 100 for dc1

### Prefix Lists (VPC Managed Prefix Lists associated to Core Network)
- `dc1Prefixes` → 10.1.0.0/16
- `dc2Prefixes` → 10.2.0.0/16
- `dc3Prefixes` → 10.3.0.0/16

### Failover
If DC1's Direct Connect fails, traffic for 10.1.0.0/16 automatically fails over to DC2 (LP 200), then DC3 (LP 100). Traffic traverses the MPLS backbone to reach DC1.

---

## Scenario 3: ASN Conflict Resolution with replace-asn-list

**Regions:** ap-southeast-2 (DC1 via DX), us-west-2 (DC2 via VPN, DC3 via DC2 metro)  
**Problem:** Two ASN conflicts prevent end-to-end communication:
- (A) DC1 and DC2 both use ASN 65000 → BGP loop detection rejects routes
- (B) DC3 uses ASN 64512 → conflicts with CNE ASN in ap-southeast-2

### Topology
```
DC1-S3 (ASN 65000) ── DX ──→ DXGW-Hybrid-AU ──→ Hybrid Segment (ap-southeast-2)
                                                    [label: dc1inbound]

DC2-S3 (ASN 65000) ── VPN ──→ CNE us-west-2 ──→ Hybrid Segment
                                                    [label: dc2inbound]

DC3-S3 (ASN 64512) ── Metro Fiber ──→ DC2-S3 ── VPN ──→ CNE us-west-2
```

### ASN Replacement Table
| Source | Original ASN | Replacement ASN | Reason |
|--------|-------------|----------------|--------|
| DC1 (Direct Connect) | 65000 | 65550 | Avoid loop detection at DC2 |
| DC2 (Site-to-Site VPN) | 65000 | 65551 | Avoid loop detection at DC1 |
| DC3 (via DC2 metro fiber) | 64512 | 65552 | Avoid conflict with CNE ASN |

### Routing Policies
- **replaceasndc1** (inbound, label: `dc1inbound`): Matches ASN 65000 → replace entire AS-path with [65550]
- **replaceasndc2** (inbound, label: `dc2inbound`):
  - Rule 10: Matches ASN 64512 (DC3) → replace with [65552]
  - Rule 20: Matches ASN 65000 (DC2) → replace with [65551]
  - *Rule order matters: DC3 routes carry both ASNs; Rule 10 catches DC3 first*

### Important Notes
- `replace-asn-list` overwrites the **entire AS-path** (not individual ASN substitution)
- CNE AS-path loop detection runs **before** inbound routing policies
- Replacement ASNs (65550-65552) must be outside the CNE ASN range (64512-64520)

---

## Segment Actions (with Routing Policy)

```json
{
  "action": "share",
  "mode": "attachment-route",
  "segment": "production",
  "share-with": ["hybrid"],
  "routing-policy-names": ["filterRoutesToHybrid"]
}
```

The `routing-policy-names` on the prod→hybrid share is what applies the outbound filtering policy — this is where Scenario 1's community-tagged TGW routes get dropped before reaching hybrid's DXGWs.

---

## Key Design Principles

1. **Routing policies are defined once in the core network policy** — they're not per-attachment configurations
2. **Association is via labels** — `routing-policy-label` on attachments links them to `attachment-routing-policy-rules`
3. **Direction matters**: Inbound = routes entering Cloud WAN from attachment. Outbound = routes leaving a segment during sharing.
4. **Default-allow**: Only `drop` rules filter routes. All other routes pass through implicitly.
5. **Rule evaluation order**: Lower rule-number runs first. `drop` and `allow` are terminal. Other actions (add-community, set-local-preference, replace-asn-list) are non-terminal — evaluation continues.
6. **replace-asn-list** replaces the *entire* AS-path, so earlier matched rules prevent later rules from matching on original ASNs.

---

## Files

| File | Purpose |
|------|---------|
| `cloud-wan-simulator.html` | Interactive visual topology with all 3 scenarios |
| `cloud-wan-core-network-policy.json` | Full core network policy with routing policies |
| `cloud-wan-simulator.md` | This documentation |
