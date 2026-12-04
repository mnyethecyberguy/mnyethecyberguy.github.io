---
icon: lucide/pencil-ruler
tags:
  - Zero Trust
---

# Zero Trust Architecture

Zero trust architecture (ZTA) is an enterprise’s cybersecurity plan that utilizes zero trust concepts and encompasses component relationships, workflow planning, and access policies. ZTA enables secure authorized access to enterprise resources that are distributed across on-premises and multiple cloud environments, while enabling a hybrid workforce and partners to access resources from anywhere, at any time, from any device in support of the organization’s mission.

## General ZTA Reference Architecture

In the NIST NCCoE publication *Implementing a Zero Trust Architecture*[^1], we see a high-level representation of the logical components of a ZTA illustrated.  It consists of three types of core components: Policy Engine (PE), Policy Administrator (PA), and Policy Enforcement Point (PEP), as well as several supporting components that assist the policy engine in making its decisions by providing data and policy rules related to areas such as identity, credential, and access management (ICAM); endpoint security; security analytics; data security; and resource protection. This diagram also shows the slicing between the control plane and data plane. 

![Zero Trust Architecture Logical Components](../assets/images/zta-general-architecture.png) 

## ZTA Core Components

`Policy Engine (PE)`

: The Policy Engine handles the ultimate decision to grant, deny, or revoke access to a resource for a given subject. The PE calculates the trust scores/confidence levels and ultimate access decisions based on enterprise policy and information from supporting components.

`Policy Administrator (PA)`

: The PA executes the PE’s policy decision by sending commands to the PEP to establish and terminate the communications path between the subject and the resource. It generates any session-specific authentication and authorization token or credential used by the subject to access the enterprise resource.

`Policy Enforcement Point (PEP)`

: The PEP guards the trust zone that hosts one or more enterprise resources. It handles enabling, monitoring, and eventually terminating connections between subjects and enterprise resources. It operates based on commands that it receives from the PA. If an enterprise has highly distributed systems, it may have many PEPs to protect resources in different locations; it may also have multiple PEPs to support load balancing.

`Policy Decision Point (PDP)`

: When combined, the functions of the PE and PA comprise a PDP. The PDP is where the decision as to whether or not to permit a subject to access a resource is made. The PIPs provide various types of telemetry and other information needed for the PDP to make informed access decisions. The PEP is the location at which this access decision is enforced.

## ZTA Supporting Components

ZTA supporting components are integral to other enterprise systems and provide information that the PE uses to make to ZTA policy decisions. The sets of information that are collected by the ZTA supporting components and used as input to ZTA policy decisions are referred to as Policy Information Points (PIPs). ZTA supporting components and policy information fall into the following categories:

- **ICAM**: ICAM components include the strategy, technology, and governance for creating, storing, and managing subject (e.g., enterprise user) accounts and identity records and their access to enterprise resources. Aspects of ICAM include:

    - Identity management
    - Access and credential management
    - Federated identity
    - Identity governance
    - Multi-factor authentication

- **Endpoint Security**

    - Endpoint Detection and Response (EDR)/Endpoint Protection Platform (EPP)

        - Host-based firewall
        - Malware protection
        - Vulnerability/threat mitigation
        - Host intrusion protection

    - Unified endpoint management (UEM)/mobile device management (MDM)

        - Endpoint compliance
        - Application protection
        - Data protection enforcement
  
    - Continuous diagnostics and mitigation (CDM)

- **Data Security**: The data security component includes the policies that an enterprise needs to secure access to enterprise resources, as well as the means to protect data at rest and in transit. Aspects of data security include the following capabilities:

    - Data discovery
    - Data classification, labeling, and sanitization
    - Data encryption
    - Data integrity
    - Data availability
    - Data access protection and exfiltration
    - Auditing and compliance

- **Security Analytics**

    - SIEM
    - SOAR
    - Vulnerability scanning and assessment
    - Network discovery
    - Security controls validation
    - Identity monitoring
    - Security monitoring
    - Application protection and response
    - Cloud access permission manager
    - Security analytics and access monitoring
    - Network monitoring
    - Traffic inspection
    - Endpoint monitoring
    - Threat intelligence
    - User behavior analytics
    - Firmware assurance
    - Centralized management

- **Resource protection**: This category includes build components that do not fit neatly into one of the four supporting component/PIP categories enumerated above. They include components that are deployed on-premises or in the cloud to serve as proxies for a resource or otherwise protect it through monitoring and control, as well as secure desktops and workstations.

    - Application connector
    - Cloud workload protection
    - Cloud security posture management

## ZTA Deployment Approaches

The reference architecture depicted above is intentionally general and is not meant to describe any particular ZTA deployment approach. Implementing Zero Trust requires the verification of anything and everything that 
tries to connect to assets before granting access, and the continued evaluation of sessions during 
the entire duration of the connection. There are several ways that an enterprise can enact a ZTA for workflows. A full ZT solution will include elements of all three approaches. The approaches include **enhanced identity governance (EIG)**, **microsegmentation**, and **Software Defined Perimeter (SDP)**.

- **Enhanced Identity Governance (EIG)**: This approach uses the identity of actors as the key component of policy creation. Enterprise resource access policies are based on identity and assigned attributes. The primary requirement for resource access is based on the access privileges granted to the given subject. 
- **Microsegmentation**: This involves placing individual or groups of resources on a unique network segment protected by a gateway security component. In this approach, the enterprise places infrastructure devices such as intelligent switches (or routers) or next generation firewalls (NGFWs) or special purpose gateway devices to act as PEPs protecting each resource or small group of related resources. Alternatively (or additionally), the enterprise may choose to implement host-based micro-segmentation using software agents or firewalls on the endpoint assets.
- **Software Defined Perimeter**: The last approach uses the network infrastructure to implement a ZTA. This can be achieved by using an overlay network (i.e., layer 7 but also could be set up lower of the OSI network stack). These approaches frequently include concepts from Software Defined Networks (SDN). A common implementation of this includes an agent and resource gateway model that establishes a secure channel used for communication between the client and resource.


## Additional References

[^1]:
    Implementing a Zero Trust Architecture, NIST NCCoE (2020). <https://www.nccoe.nist.gov/sites/default/files/legacy-files/zta-project-description-final.pdf>
[^2]:
    NIST Special Publication 1800-35: Implementing a Zero Trust Architecture (2025). <https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.1800-35.pdf>