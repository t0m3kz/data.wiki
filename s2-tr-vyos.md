# Documentation for S2-TR-VYOS

## Interfaces

| Interface | Subinterface | Addresses |
| --- | --- | --- |
| eth0 | N/A | N/A |
| eth1 | N/A | 10.0.3.2/24 |
| eth2 | 200 | 44.11.1.1/24 |
| eth2 | 201 | 44.11.2.1/24 |
| eth2 | 202 | 44.11.3.1/24 |
| eth2 | 203 | 10.7.3.1/25 |
| eth2 | 204 | 10.8.3.1/25 |
| tun0 | N/A | 192.168.0.2/31 |

## VRFs

| VRF Name | Table | Static Routes |
| --- | --- | --- |
| MANAGEMENT | 100 |0.0.0.0/0 -> 172.100.200.1 |
| default | 1 |10.0.0.0/8 -> 10.0.3.1, 44.0.0.0/8 -> 10.0.3.1 |

## BGP Neighbors

| Neighbor | Remote AS | Address Family | Weight | Soft Reconfiguration |
| --- | --- | --- | --- | --- |
| 192.168.0.3 | 65012 |  ipv4-unicast | 100 | Yes |


## Services

| Service | Settings |
| --- | --- |
| ntp | 10.252.2.1, 10.252.2.2 |
