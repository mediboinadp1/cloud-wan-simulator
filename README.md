# Cloud WAN Simulator — Kiro CLI Agent

An interactive AWS Cloud WAN topology builder and routing policy simulator, powered by a Kiro CLI agent.

## Features

- **Interactive Topology Visualization** — Open the HTML file in a browser to see the full Cloud WAN architecture with animated traffic flows
- **Natural Language Topology Building** — Tell the agent what you want (e.g., "add a VPC in eu-west-1 to the prod segment") and it updates the simulator
- **BGP Path Selection Simulation** — Full BGP best-path selection with Local Preference, AS_PATH, MED, communities
- **Failover & Failback** — Simulate DX circuit or MPLS link failures with automatic weighted rerouting
- **Routing Policies** — Community tagging, local preference steering, ASN conflict resolution
- **3 Real-World Scenarios** — TGW route filtering, multi-DC path selection, ASN replacement

## Quick Start

### Prerequisites

- [Kiro IDE](https://kiro.dev) installed (includes `kiro-cli`)

### Clone & Run

```bash
git clone https://github.com/mediboinadp1/cloud-wan-simulator.git
cd cloud-wan-simulator
kiro-cli chat --agent cloud-wan-simulator
```

Classic mode (for a direct prompt interface):

```bash
kiro-cli chat --agent cloud-wan-simulator --classic
```

### View the Simulator

Open `cloud-wan-simulator.html` in any browser to see the interactive topology:

```bash
open cloud-wan-simulator.html
```

## Directory Structure

```
cloud-wan-simulator/
├── agent.json                                  # Agent manifest
├── agent.md                                    # Agent prompt (architecture model, rules)
├── scenarios.md                                # 3 routing policy scenarios documentation
├── cloud-wan-simulator.html                    # Interactive topology (multi-DXGW)
├── cloud-wan-simulator_single-dxgw.html        # Interactive topology (single DXGW)
├── cloud-wan-core-network-policy.json          # Core network policy (multi-DXGW)
├── cloud-wan-core-network-policy_single-dxgw.json  # Core network policy (single DXGW)
└── README.md                                   # This file
```

## What You Can Ask the Agent

### Topology Changes
```
Add a new VPC called VPC-Prod-Canada in ca-central-1 attached to the prod segment
```
```
Add a second DX Gateway for the APAC region with ASN 64513
```
```
Remove the non-prod segment sharing with hybrid
```
```
Add a VPN backup connection from DC-East to us-east-1
```

### BGP & Routing
```
Explain the BGP best-path selection from VPC-Prod-East to DC-West
```
```
What happens if I set Local Preference 300 on the DC-East DX connection?
```
```
Show me how AS_PATH prepending would make DC-West the backup for DC-East traffic
```
```
Configure active/passive DX with DC-East as primary and DC-West as backup
```

### Failover Simulation
```
Simulate a failure of the DX circuit between DC-East and Equinix DC2
```
```
What's the failover path if the MPLS link between DC-East and DC-West goes down?
```
```
Fail both DX colos for DC-Europe and show the reroute path
```

### Routing Policies
```
Add a routing policy to tag TGW routes with community 65000:1 and filter them from hybrid
```
```
Configure local preference steering so DC-East is preferred for 10.1.0.0/16
```
```
Resolve ASN conflict where two DCs both use ASN 65000
```

### Explain & Teach
```
How does segment sharing work in Cloud WAN?
```
```
Explain the difference between DX-CNE associations and DX attachments
```
```
Walk me through the traffic flow from VPC-Prod-APAC to DC-East
```
```
What are the path costs for different link types?
```

## Architecture Overview

```
┌─── VPCs ───────────────────────────────────────────────┐
│  Prod VPCs (4 regions)    Dev VPCs (4 regions)         │
└────────────┬──────────────────────┬────────────────────┘
             │ VPC attachments      │
┌────────────▼──────────────────────▼────────────────────┐
│  ┌─────────────┐  ┌──────────────┐  ┌──────────────┐  │
│  │ Prod Segment│  │Non-Prod Seg. │  │Hybrid Segment│  │
│  └──────┬──────┘  └──────┬───────┘  └──────┬───────┘  │
│         └─── segment sharing ───────────────┘          │
│                   Cloud WAN Core                       │
└────────────────────────────┬───────────────────────────┘
                             │ DX attachment
┌────────────────────────────▼───────────────────────────┐
│              DX Gateway (global, ASN 64512)             │
│              DX-CNE associations → 4 regions           │
└────────────────────────────┬───────────────────────────┘
                             │ Transit VIFs
┌────────────────────────────▼───────────────────────────┐
│  DX Colocations (2 per DC for resilience)              │
└────────────────────────────┬───────────────────────────┘
                             │
┌────────────────────────────▼───────────────────────────┐
│  Data Centers (4) — connected via MPLS backbone        │
│  DC-East ↔ DC-West ↔ DC-Europe ↔ DC-APAC              │
└────────────────────────────────────────────────────────┘
```

## Routing Policy Scenarios

The agent knows three pre-built scenarios (documented in `scenarios.md`):

| # | Scenario | Problem Solved |
|---|----------|---------------|
| 1 | TGW Route Filtering | Prevent duplicate route propagation from TGW to on-prem |
| 2 | Multi-DC Local Preference | Steer traffic to nearest DC with automatic failover |
| 3 | ASN Conflict Resolution | Handle duplicate ASNs across DCs using replace-asn-list |

Ask the agent to explain or apply any of these scenarios.

## BGP Path Selection Priority

| Priority | Attribute | Winner |
|----------|-----------|--------|
| P1 | Longest Prefix Match | More specific |
| P2 | Local Preference | Higher |
| P3 | Locally Originated | Local route |
| P4 | AS_PATH Length | Shorter |
| P5 | Origin Type | IGP > EGP > Incomplete |
| P6 | MED | Lower |
| P7 | eBGP over iBGP | eBGP |
| P8+ | Hop Count / Router ID | Lower |

## Path Costs (Failover Routing)

| Link Type | Cost |
|-----------|------|
| MPLS (primary) | 1 |
| DX Circuit | 2 |
| TGW Attachment | 2 |
| WAN (Cloud WAN backbone) | 3 |
| VPN | 5 |
| MPLS (secondary) | 6 |
| Peering | 7 |

## License

Internal use — AWS Cloud WAN architecture simulation and learning tool.
