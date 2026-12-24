[Completion summary and commands](COMPLETION.md)

# Rogue laptop plugged in under the lobby desk

_Level: intermediate — Network Security & Firewalls — Switch Hardening · Unused Port Lockdown · VLANs · Incident Response_

**Status: Verified.** Completed on 2026-12-24; every requirement was machine-checked against the network built in BuildTheNet and passed.

Snapshot taken 2026-12-24. Built in a simulation — no physical or production equipment was involved.

## Scenario

A branch manager at Harbor Point Bank found a laptop nobody recognises zip-tied under the customer lobby desk, cabled into the wall jack. Security has photographed it and left it in place so you can work the incident. The lobby jack is patched to HPB-ACC-SW02 FastEthernet0/4. The laptop is on the network right now and may be talking to HPB-FILE-SRV01, which holds the core banking exports.

### Why it matters

A live jack in a public area is the cheapest way into a bank. Lobby, meeting-room and waiting-area jacks should be dead unless a named device needs them, and a port that was "temporarily" re-enabled is the usual way they come back to life.

ATT&CK hypothesis · T1200 Hardware Additions. Confirm an unauthorized device at the lobby jack against inventory.

Scope affected assets and critical services. Preserve volatile evidence and use a trusted channel for coordination. Contain active harm promptly, then remove the cause, validate recovery with service owners and document lessons learned.

## Requirements

| # | Requirement | Status | Checked by |
|---|---|---|---|
| 1 | The rogue laptop can no longer reach HPB-FILE-SRV01 or its gateway. | Passed | Sandbox check |
| 2 | The lobby jack (HPB-ACC-SW02 Fa0/4) is shut down and parked in VLAN 999, like every other unused port. | Passed | Sandbox check |
| 3 | Nothing else breaks: staff on both floors still reach HPB-FILE-SRV01 and the internet, finance still reaches HPB-APP-SRV01, the NMS still reaches every switch over SSH, and customers still reach the website over HTTPS. | Passed | Sandbox check |

## Topology

![Topology diagram](topology.svg)

## Addressing

| Device | Interface | Address | Mask | Mode | Gateway |
|---|---|---|---|---|---|
| ISP-PE1 | GigabitEthernet0/0 | 203.0.113.1/29 | 255.255.255.248 | routed |  |
| ISP-PE1 | GigabitEthernet0/1 | 198.51.100.1/24 | 255.255.255.0 | routed |  |
| INET-HOST | FastEthernet0 | 198.51.100.66/24 | 255.255.255.0 | VLAN 1 | 198.51.100.1 |
| HPB-EDGE-RTR01 | GigabitEthernet0/0 | 203.0.113.2/29 | 255.255.255.248 | routed |  |
| HPB-EDGE-RTR01 | GigabitEthernet0/1 | 10.21.254.1/30 | 255.255.255.252 | routed |  |
| HPB-EDGE-FW01 | GigabitEthernet0/0 | 10.21.254.2/30 | 255.255.255.252 | routed |  |
| HPB-EDGE-FW01 | GigabitEthernet0/1 | 10.21.0.1/30 | 255.255.255.252 | routed |  |
| HPB-EDGE-FW01 | GigabitEthernet0/2 | 172.16.21.1/24 | 255.255.255.0 | routed |  |
| HPB-WEB-DMZ01 | FastEthernet0 | 172.16.21.10/24 | 255.255.255.0 | VLAN 1 | 172.16.21.1 |
| HPB-CORE-RTR01 | GigabitEthernet0/0 | 10.21.0.2/30 | 255.255.255.252 | routed |  |
| HPB-CORE-RTR01 | GigabitEthernet0/1.10 | 10.21.10.1/24 | 255.255.255.0 | routed |  |
| HPB-CORE-RTR01 | GigabitEthernet0/1.20 | 10.21.20.1/24 | 255.255.255.0 | routed |  |
| HPB-CORE-RTR01 | GigabitEthernet0/1.30 | 10.21.30.1/24 | 255.255.255.0 | routed |  |
| HPB-CORE-RTR01 | GigabitEthernet0/1.99 | 10.21.99.1/24 | 255.255.255.0 | routed |  |
| HPB-DIST-SW01 | Vlan99 | 10.21.99.2/24 | 255.255.255.0 | routed |  |
| HPB-ACC-SW01 | Vlan99 | 10.21.99.3/24 | 255.255.255.0 | routed |  |
| HPB-ACC-SW02 | Vlan99 | 10.21.99.4/24 | 255.255.255.0 | routed |  |
| HPB-FILE-SRV01 | FastEthernet0 | 10.21.30.10/24 | 255.255.255.0 | VLAN 1 | 10.21.30.1 |
| HPB-NMS01 | FastEthernet0 | 10.21.99.50/24 | 255.255.255.0 | VLAN 1 | 10.21.99.1 |
| HPB-PC-USR01 | FastEthernet0 | 10.21.10.21/24 | 255.255.255.0 | VLAN 1 | 10.21.10.1 |
| HPB-PC-FIN01 | FastEthernet0 | 10.21.20.31/24 | 255.255.255.0 | VLAN 1 | 10.21.20.1 |
| HPB-PC-USR02 | FastEthernet0 | 10.21.10.22/24 | 255.255.255.0 | VLAN 1 | 10.21.10.1 |
| HPB-PC-FIN02 | FastEthernet0 | 10.21.20.32/24 | 255.255.255.0 | VLAN 1 | 10.21.20.1 |
| HPB-ACC-SW03 | Vlan99 | 10.21.99.5/24 | 255.255.255.0 | routed |  |
| HPB-ACC-SW04 | Vlan99 | 10.21.99.6/24 | 255.255.255.0 | routed |  |
| HPB-SRV-SW01 | Vlan99 | 10.21.99.7/24 | 255.255.255.0 | routed |  |
| HPB-DC01 | FastEthernet0 | 10.21.30.5/24 | 255.255.255.0 | VLAN 1 | 10.21.30.1 |
| HPB-APP-SRV01 | FastEthernet0 | 10.21.30.20/24 | 255.255.255.0 | VLAN 1 | 10.21.30.1 |
| HPB-BKP-SRV01 | FastEthernet0 | 10.21.30.40/24 | 255.255.255.0 | VLAN 1 | 10.21.30.1 |
| HPB-PC-USR03 | FastEthernet0 | 10.21.10.23/24 | 255.255.255.0 | VLAN 1 | 10.21.10.1 |
| HPB-PC-USR04 | FastEthernet0 | 10.21.10.24/24 | 255.255.255.0 | VLAN 1 | 10.21.10.1 |
| HPB-PC-FIN03 | FastEthernet0 | 10.21.20.33/24 | 255.255.255.0 | VLAN 1 | 10.21.20.1 |
| HPB-PRN-FL2-01 | FastEthernet0 | 10.21.10.71/24 | 255.255.255.0 | VLAN 1 | 10.21.10.1 |
| HPB-AP-FL2-01 | GigabitEthernet0 | 10.21.99.31/24 | 255.255.255.0 | VLAN 1 |  |
| HPB-PC-USR05 | FastEthernet0 | 10.21.10.25/24 | 255.255.255.0 | VLAN 1 | 10.21.10.1 |
| HPB-PC-USR06 | FastEthernet0 | 10.21.10.26/24 | 255.255.255.0 | VLAN 1 | 10.21.10.1 |
| HPB-PC-FIN04 | FastEthernet0 | 10.21.20.34/24 | 255.255.255.0 | VLAN 1 | 10.21.20.1 |
| HPB-PRN-FL2-02 | FastEthernet0 | 10.21.10.72/24 | 255.255.255.0 | VLAN 1 | 10.21.10.1 |
| HPB-AP-FL2-02 | GigabitEthernet0 | 10.21.99.32/24 | 255.255.255.0 | VLAN 1 |  |
| UNKNOWN-LT | FastEthernet0 | 10.21.20.77/24 | 255.255.255.0 | VLAN 1 | 10.21.20.1 |

## Device configurations

Running-configs as `show running-config` prints them in the BuildTheNet sandbox. <removed>

- [ISP-PE1](configs/ISP-PE1.txt)
- [HPB-EDGE-RTR01](configs/HPB-EDGE-RTR01.txt)
- [HPB-EDGE-FW01](configs/HPB-EDGE-FW01.txt)
- [HPB-CORE-RTR01](configs/HPB-CORE-RTR01.txt)
- [HPB-DIST-SW01](configs/HPB-DIST-SW01.txt)
- [HPB-ACC-SW01](configs/HPB-ACC-SW01.txt)
- [HPB-ACC-SW02](configs/HPB-ACC-SW02.txt)
- [HPB-ACC-SW03](configs/HPB-ACC-SW03.txt)
- [HPB-ACC-SW04](configs/HPB-ACC-SW04.txt)
- [HPB-SRV-SW01](configs/HPB-SRV-SW01.txt)

---

Built on [BuildTheNet](https://www.buildthenet.io)
