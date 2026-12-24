# Rogue laptop plugged in under the lobby desk

BuildTheNet · Verified

Verified that the rogue laptop can no longer reach HPB-FILE-SRV01 or its gateway.

## Objective

The rogue laptop can no longer reach HPB-FILE-SRV01 or its gateway.
The lobby jack (HPB-ACC-SW02 Fa0/4) is shut down and parked in VLAN 999, like every other unused port.
Nothing else breaks: staff on both floors still reach HPB-FILE-SRV01 and the internet, finance still reaches HPB-APP-SRV01, the NMS still reaches every switch over SSH, and customers still reach the website over HTTPS.

## Starting state

A branch manager at Harbor Point Bank found a laptop nobody recognises zip-tied under the customer lobby desk, cabled into the wall jack. Security has photographed it and left it in place so you can work the incident. The lobby jack is patched to HPB-ACC-SW02 FastEthernet0/4. The laptop is on the network right now and may be talking to HPB-FILE-SRV01, which holds the core banking exports.

## Commands and actions

    HPB-ACC-SW02> en
    HPB-ACC-SW02# show interfaces status 
    HPB-ACC-SW02# int fa0/4
    HPB-ACC-SW02(config)# sw m acc
    HPB-ACC-SW02(config)# sw acc vlan 999
    HPB-ACC-SW02(config-if)# shutdown 
    HPB-ACC-SW02(config)# ex
    HPB-ACC-SW02# show interfaces status

## Final verified state

- Passed — The rogue laptop can no longer reach HPB-FILE-SRV01 or its gateway.
- Passed — The lobby jack (HPB-ACC-SW02 Fa0/4) is shut down and parked in VLAN 999, like every other unused port.
- Passed — Nothing else breaks: staff on both floors still reach HPB-FILE-SRV01 and the internet, finance still reaches HPB-APP-SRV01, the NMS still reaches every switch over SSH, and customers still reach the website over HTTPS.

Skills practiced — Switch Hardening, Unused Port Lockdown, VLANs, Incident Response

180 XP

https://www.buildthenet.io/
