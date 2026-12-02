# School Classroom Network — Cisco Packet Tracer

A small network for one school classroom, built and tested in Cisco Packet Tracer.
Students, the teacher and the server are separated into their own VLANs, a single
router routes between them (router-on-a-stick), and a server hands out IP
addresses to every PC through DHCP.

![Topology](screenshots/01-topology.png)

## Devices

| Device       | Model                | Role                                  |
|--------------|----------------------|---------------------------------------|
| Router1      | Cisco 2911           | Routing between VLANs, DHCP relay     |
| Switch1      | Cisco 2960-24TT      | Access switch, VLANs, trunk to router |
| PC7 – PC21   | PC-PT (15 PCs)       | Student computers                     |
| teacher      | PC-PT                | Teacher computer                      |
| Server1      | Server-PT            | DHCP server                           |

## VLANs

| VLAN | Name     | Switch ports   | Network          | Gateway       |
|------|----------|----------------|------------------|---------------|
| 10   | Students | Fa0/1 – Fa0/15 | 192.168.10.0 /24 | 192.168.10.1  |
| 20   | Teacher  | Fa0/16         | 192.168.20.0 /24 | 192.168.20.1  |
| 30   | Servers  | Gi0/1          | 192.168.30.0 /24 | 192.168.30.1  |

Trunk: **Switch1 Gi0/2 ↔ Router1 Gi0/0** (802.1Q).

## Addressing

| Device / interface | IP address     | How it is set       |
|--------------------|----------------|---------------------|
| Router1 Gi0/0.10   | 192.168.10.1   | static              |
| Router1 Gi0/0.20   | 192.168.20.1   | static              |
| Router1 Gi0/0.30   | 192.168.30.1   | static              |
| Server1            | 192.168.30.10  | static              |
| Student PCs        | 192.168.10.10+ | DHCP (pool Students)|
| Teacher PC         | 192.168.20.10+ | DHCP (pool Teacher) |

All networks use mask 255.255.255.0.

## What was configured

1. **VLANs on the switch.** VLAN 10, 20 and 30 created and access ports assigned.
   → [`configs/switch.txt`](configs/switch.txt)
2. **Trunk.** Switch port Gi0/2 set to trunk so all three VLANs travel over one cable to the router.
3. **Router-on-a-stick.** Three subinterfaces on Gi0/0, one per VLAN, each with
   `encapsulation dot1Q` and the gateway IP for that VLAN.
   → [`configs/router.txt`](configs/router.txt)
4. **DHCP relay.** `ip helper-address 192.168.30.10` on the Students and Teacher
   subinterfaces, so DHCP requests reach the server in another VLAN.
5. **DHCP server.** Server1 has a static IP and two pools, Students and Teacher.
   → [`configs/server-dhcp.md`](configs/server-dhcp.md)

## Troubleshooting

The network didn't work on the first try. These are the problems I found and fixed:

| Symptom | Cause | Fix |
|---------|-------|-----|
| Router refused the IP on `Gi0/0.30` | IP was entered before the VLAN tag | Run `encapsulation dot1Q 30` first, then `ip address` |
| Students got wrong / no addresses | Students pool start IP was `192.168.30.10` (server network) | Changed start IP to `192.168.10.10` |
| Server unreachable | Server1 had no IP address | Set static `192.168.30.10`, gateway `192.168.30.1` |
| VLANs never reached the router | Trunk was configured on Fa0/17, but the router cable was actually on **Gi0/2** | Configured trunk on Gi0/2 (checked with `show interfaces trunk`) |

Lesson learned: check which port the cable is *really* plugged into before configuring it.

## Result

PC21 (student, VLAN 10) gets its address from DHCP and pings Server1 (VLAN 30).
The first ping times out while ARP resolves, then 4/4 replies.
**TTL=127** (not 128) shows the packet went through the router, so inter-VLAN routing works.

| | |
|---|---|
| ![show vlan brief](screenshots/02-show-vlan-brief.png) | ![trunk](screenshots/03-trunk-gi0-2.png) |
| `show vlan brief` | `show interfaces trunk` on Gi0/2 |
| ![router](screenshots/04-router-subinterfaces.png) | ![server](screenshots/05-server-ipconfig-ping-gateway.png) |
| Router subinterfaces (while fixing `.30`) | Server1 IP and ping to its gateway |

![PC21 ping server](screenshots/06-pc21-ping-server.png)

## How to reproduce

1. Open Cisco Packet Tracer and place: one 2911 router, one 2960 switch, 16 PCs, one server.
2. Cable: PCs → Fa0/1–Fa0/16, server → Gi0/1, router Gi0/0 → switch Gi0/2.
3. Paste [`configs/switch.txt`](configs/switch.txt) into the switch CLI.
4. Paste [`configs/router.txt`](configs/router.txt) into the router CLI.
5. Set up Server1 as in [`configs/server-dhcp.md`](configs/server-dhcp.md).
6. On each PC: Desktop → IP Configuration → **DHCP**.
7. Test from any student PC: `ping 192.168.30.10`.

## Next steps

- Connect a simulated "internet" (ISP router) with NAT.
- Add an ACL so student PCs can't reach the teacher's VLAN.

---

## 🇷🇺 Кратко на русском

Учебный проект: сеть школьного класса в Cisco Packet Tracer.

- **Оборудование:** маршрутизатор Cisco 2911, коммутатор Cisco 2960, 15 ученических ПК, ПК учителя и сервер.
- **VLAN:** 10 — ученики (Fa0/1–15), 20 — учитель (Fa0/16), 30 — сервер (Gi0/1).
- **Router-on-a-stick:** один кабель (trunk Gi0/2 ↔ Gi0/0), на роутере три подынтерфейса — по одному на VLAN.
- **DHCP:** сервер 192.168.30.10 раздаёт адреса ученикам и учителю, роутер пересылает запросы через `ip helper-address`.
- **Что пошло не так и как исправил:** IP на подынтерфейсе вводился раньше `encapsulation dot1Q`; в пуле Students стоял неверный начальный адрес; у сервера не было IP; trunk был настроен не на том порту (Fa0/17 вместо Gi0/2).
- **Результат:** PC21 получил адрес по DHCP и пингует сервер в другом VLAN (TTL=127 — пакет прошёл через роутер).
