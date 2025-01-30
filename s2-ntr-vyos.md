# Documentation for S2-NTR-VYOS

## Interfaces

| Interface | Subinterface | Addresses |
| --- | --- | --- |
| eth0 | N/A | N/A |
| eth1 | N/A | 10.0.4.2/24 |
| eth2 | 300 | 44.11.4.1/24 |
| eth2 | 301 | 44.11.5.1/24 |
| eth2 | 302 | 44.11.6.1/24 |
| tun0 | N/A | 192.168.0.3/31 |

## VRFs

| VRF Name | Table | Static Routes |
| --- | --- | --- |
| MANAGEMENT | 100 |0.0.0.0/0 -> 172.100.200.1 |
| default | 1 |10.0.0.0/8 -> 10.0.4.1, 44.0.0.0/8 -> 10.0.4.1 |

## BGP Neighbors

| Neighbor | Remote AS | Address Family | Weight | Soft Reconfiguration |
| --- | --- | --- | --- | --- |
| 192.168.0.2 | 65002 |  ipv4-unicast | 100 | Yes |


## Services

| Service | Settings |
| --- | --- |
| ntp | 10.252.2.1, 10.252.2.2 |
