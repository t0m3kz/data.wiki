# ACI Tenant Design Document - TENANT_2

## 1. Introduction

This document outlines the design and implementation of an Application Centric Infrastructure (ACI) tenant for  Client
The purpose of this document is to provide a comprehensive overview of the ACI tenant design, including the network topology,
application profiles, endpoint groups, and contracts. This document will serve as a reference for the implementation and ongoing management of the ACI tenant.

## 2. Tenant TENANT_2 Overview
The  ACI tenant is designed to support the organization's business applications and services.
The tenant id deployed on a Cisco Application Policy Infrastructure Controller (APIC) cluster,
which will provide centralized management and automation of the ACI fabric.

## 3. Network Topology
The ACI fabric consists of multiple leaf and spine switches,
providing a high-performance, low-latency network for the tenant's applications and services.
The fabric will is connected to the existing  data center network via Layer 3 connections,
allowing for seamless integration with existing infrastructure.

## 4. Virtual Networking

The ACI tenant utilize Virtual Extensible LAN (VXLAN) technology to provide Layer 2 and Layer 3 connectivity between endpoint groups (EPGs)
within the tenant. VXLAN will enable the tenant to scale beyond traditional VLAN limitations and provide a flexible,
scalable networking solution for the organization's applications and services.

Following VRFS are deployeed in the fabric
### PROD_VRF

Inside of the PROD_VRF we deployed following BDS:
| Name                             | Description    | Subnets  |
| ------------------------------- | ------- | ---------------- |

## 5. Application Profiles

The ACI tenant will includes multiple application profiles, each representing a specific business application or service.
These application profiles will define the connectivity and security requirements for each application,
ensuring that the appropriate policies are enforced within the ACI fabric.



## 6. Endpoint Groups (EPGs)

Endpoint groups (EPGs) will be used to group together similar application components within each application profile.
EPGs are used to define the connectivity and security policies for each group of application components.

**Sample EPGs:**



## 7. Contracts

Contracts will be used to define the allowed communication between EPGs within the ACI tenant.
Contracts will enforce the required security policies and ensure that only the necessary communication is allowed between application components.

**Sample Contracts:**

- Contract_1: Web Services to Database Services
- Contract_2: File Storage Services to Database Services

## 8. L3Outs



## 9. Conclusion

This ACI tenant design document provides a comprehensive overview of the implementation for the  ACI tenant.
By following the design principles and implementation outlined in this document, the organization is able to successfully deploy and manage their ACI tenant, providing a scalable, flexible, and secure networking solution for their business applications and services.