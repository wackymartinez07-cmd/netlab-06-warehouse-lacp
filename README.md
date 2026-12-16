# Warehouse: keep dispatch online after one uplink fails

A packing station needs its dispatch page even if an uplink fails. SW1 and SW2 run active LACP on both gigabit links, joining them into one logical layer-2 channel.

**Observed outcome.** Both switches reported Po1(SU) with both ports bundled. With SW1 G0/1 down, each still showed G0/2(P) and PC1 fetched `netlab-06-SRV1`. Both members returned to P after restoration and reopening.

[Cisco’s Catalyst 2960 EtherChannel guide](https://www.cisco.com/c/en/us/td/docs/switches/lan/catalyst2960/software/release/15-2_1_e/configuration/guide/2960_scg/swethchl.html) describes LACP aggregation and member state.

## Reading the topology

![PC1 is on SW2 and dispatch SRV1 is on SW1. The two dashed links are members of Port-channel1. All endpoints use one untagged LAN; R1 is not on the local service path.](evidence/topology.png)

PC1 is on SW2 and dispatch SRV1 is on SW1. The two dashed links are members of Port-channel1. All endpoints use one untagged LAN; R1 is not on the local service path.

G = GigabitEthernet; F = FastEthernet. Hosts use F0. The address table describes the checked-in intent.

| Device | IPv4 interfaces (CIDR) | Gateway |
|---|---|---|
| R1 | G0/0 10.6.10.1/24 | — |
| PC1 | F0 10.6.10.11/24 | 10.6.10.1 |
| SRV1 | F0 10.6.10.10/24 | 10.6.10.1 |

| Endpoint | Peer | Cable |
|---|---|---|
| R1 G0/0 | SW1 F0/24 | straight |
| SW2 F0/1 | PC1 F0 | straight |
| SW1 F0/1 | SRV1 F0 | straight |
| SW1 G0/1 | SW2 G0/1 | cross |
| SW1 G0/2 | SW2 G0/2 | cross |

## Rebuild offline

Use Python 3.11+, Git and [uv](https://docs.astral.sh/uv/guides/tools/). Run from this repository. The first build downloads the isolated Python 3.13 / Ansible Core 2.19.5 tool environment if needed. Python derives the address plan with strict IPv4 network arithmetic. Ansible writes a native PTBuilder plan on localhost. It never connects to simulated devices.

```sh
set -e
python3 lab.py build
before=$(sha256sum build/plan.json)
python3 lab.py build  # localhost recap: changed=0
test "$before" = "$(sha256sum build/plan.json)"
python3 lab.py check build/plan.json
python3 -m unittest -q test_lab
sha256sum build/plan.json lab.pkt
```

Compare both hashes with [the captured results](evidence/results.json). A failed build is not deployable. Editing `intent.json` changes the rendered design, not the included Packet Tracer snapshot; regenerate addresses in the probes if you renumber it.

## Replay in Packet Tracer

Use Packet Tracer 9.0.1.0858 with the [PTBuilder MCP](https://github.com/mats2208/mcp-packet-tracer). The blocks below show tool names and JSON arguments, not shell commands. To inspect the saved network, open `lab.pkt` in a dedicated session, run `pt_fast_forward {}` in Realtime and skip directly to the baseline probes. Do **not** reconfigure the saved network first.

1. Before building from scratch, check `pt_bridge_status`, `pt_query_topology`, `pt_project_metadata`, `pt_canvas_info` and the visible canvas. Use a dedicated blank project; preserve it with `pt_save_project` in a new directory, overwrite disabled. Never replace someone else's work. Deploy one lab at a time.
2. Set `plan_json` to the complete UTF-8 **string** read from `build/plan.json`. Pass that same argument to `pt_validate_plan`, then `pt_generate_configs` and finally `pt_live_deploy`. Stop on errors, rejected commands or mismatched counts (5 devices, 5 links). Advance time with `pt_fast_forward {}`. On failure correct the input and rebuild from the clean baseline, not a partial deployment.
3. Set up the services below only after a new deployment.

```text
pt_server_http {"device":"SRV1","enable":true,"pages":{"index.html":"<html><body>netlab-06-SRV1</body></html>"}}
```

4. Compare `pt_export_topology {}` with the port table, `pt_diff` with that same `plan_json`, and `pt_health_check {}` with the recorded checks. Ignore only the implicit power object and unnumbered layer-2 ports. Expect no duplicate IPs or failed physical links.

### Baseline probes

```text
pt_cli {"device":"SW1","commands":["enable","show etherchannel summary"]}
pt_cli {"device":"SW2","commands":["enable","show etherchannel summary"]}
pt_verify_connectivity {"from_device":"PC1","to_ip":"10.6.10.10"}
pt_web_browser {"device":"PC1","url":"http://10.6.10.10","timeout":10}
```

Read the summary on both switches. SU means a layer-2 channel in use; P identifies a bundled member and D a down member. Require a fresh PC1 ping and the dispatch marker as well as the channel state.

### Fail and recover

Run the fault commands below, advancing simulated time with `pt_fast_forward {}` after shutdown until the indicated state is visible. Use the recovery block even if a probe fails. Do not save during the outage.

```text
pt_cli {"device":"SW1","commands":["enable","configure terminal","interface GigabitEthernet0/1","shutdown","exit","end"]}
pt_cli {"device":"SW1","commands":["enable","show ip interface brief"]}
pt_cli {"device":"SW1","commands":["enable","show etherchannel summary"]}
pt_cli {"device":"SW2","commands":["enable","show etherchannel summary"]}
pt_verify_connectivity {"from_device":"PC1","to_ip":"10.6.10.10"}
pt_web_browser {"device":"PC1","url":"http://10.6.10.10","timeout":4}
```

Restore in a finally block, advance time again and repeat the normal checks:

```text
pt_cli {"device":"SW1","commands":["enable","configure terminal","interface GigabitEthernet0/1","no shutdown","exit","end"]}
pt_cli {"device":"SW1","commands":["enable","show ip interface brief"]}
pt_cli {"device":"SW1","commands":["enable","show etherchannel summary"]}
pt_cli {"device":"SW2","commands":["enable","show etherchannel summary"]}
pt_verify_connectivity {"from_device":"PC1","to_ip":"10.6.10.10"}
pt_web_browser {"device":"PC1","url":"http://10.6.10.10","timeout":4}
```

### Rebuild the editable diagram

The saved project already includes the dispatch story and a normal, degraded and restored membership diagram. On a **fresh deployment only**, load [presentation.json](presentation.json). Pass its `description` to `pt_project_metadata`, then pass each object in `notes` directly to `pt_add_note` in order. Keep the HTML intact. Use the live summary to verify actual membership; revise the labels if you change the ports.

Layout inspiration: [parallel switch uplinks in a Packet Tracer campus](https://github.com/Jayasree232006/University-Campus-Network/blob/HEAD/network-topology.png).

### Persistence and scope

After all normal checks pass, call `pt_cli` with `commands=["enable","write memory"]` on R1, SW1, SW2. Require IOS confirmation. Save with `pt_save_project(filename="lab.pkt", directory=<new absolute directory>, overwrite=false)`, check its nonzero size, then `pt_open_project(path=<absolute saved file>)`. Advance time, repeat the inventory and normal probes without setup, and capture `pt_screenshot(filename="netlab-06-warehouse-lacp")`. Verify project identity before restoring the clean baseline.

[Evidence by phase](evidence/results.json) includes the observed HTTP bodies, control-plane readings and artifact hashes. A tool success flag alone is not an application test. One failed member tests continuity, not aggregate throughput, traffic distribution, or protection from a complete switch failure.
