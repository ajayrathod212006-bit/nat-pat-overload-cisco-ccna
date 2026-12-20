# nat-pat-overload-cisco-ccna
NAT and PAT (Port Address Translation) lab topology with three Cisco C3725 routers in a linear chain, four L2 switches, and eight VPCS hosts across four private subnets (192.168.10.0–.40.0).

Nodes (15): 3 Routers (C3725 id=1, id=2, id=3), 4 L2 Switches (R4, R5, R6, R7), 8 VPCS

Connections:
C3725(1) (fa0/0) ↔ C3725(2) (fa0/0) · C3725(2) (fa0/1) ↔ C3725(3) (fa0/0)
C3725(1) (fa0/1) ↔ R4 (e0/2) ↔ 192.168.10.2, .3
C3725(1) (fa1/0) ↔ R5 (e0/2) ↔ 192.168.20.2, .3
C3725(3) (fa0/1) ↔ R6 (e0/2) ↔ 192.168.30.2, .3
C3725(3) (fa1/0) ↔ R7 (e0/2) ↔ 192.168.40.2, .3

IP Labels:
Router-to-router links: 10.1.1.2 ↔ 10.1.1.1 and 10.1.2.1 ↔ 10.1.2.2
LAN gateways: 192.168.10.1, 192.168.20.1, 192.168.30.1, 192.168.40.1

