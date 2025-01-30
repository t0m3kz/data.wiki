# Documentation for S1-TR-VYOS

## Interfaces

| Interface | Subinterface | Addresses |
| --- | --- | --- |
| eth0 | N/A | N/A |
| eth1 | N/A | 10.0.1.2/24 |
| eth2 | 200 | 44.10.1.1/24 |
| eth2 | 201 | 44.10.2.1/24 |
| eth2 | 202 | 44.10.3.1/24 |
| eth2 | 203 | 10.18.62.1/23 |
| eth2 | 204 | 10.19.66.1/23 |
| eth2 | 205 | 10.99.66.1/23 |
| tun0 | N/A | 192.168.0.0/31 |

## VRFs

| VRF Name | Table | Static Routes |
| --- | --- | --- |
| MANAGEMENT | 100 |0.0.0.0/0 -> 172.100.200.1 |
| default | 1 |10.0.0.0/8 -> 10.0.1.1, 44.0.0.0/8 -> 10.0.1.1 |

## BGP Neighbors

| Neighbor | Remote AS | Address Family | Weight | Soft Reconfiguration |
| --- | --- | --- | --- | --- |
| 192.168.0.1 | 65011 |  ipv4-unicast | 100 | Yes |


## Services

| Service | Settings |
| --- | --- |
| ntp | 10.252.1.1, 10.252.1.2 |
