
# High-Availability Multi-Tier AWS VPC Architecture
├── README.md               <-- The main case study (Template below)
├── architecture-diagram/   <-- Place your architecture drawings here

## 📌 Project Overview
This project showcases the design and implementation of a production-ready, highly available, and secure multi-tier Virtual Private Cloud (VPC) built from first principles in AWS. The architecture is explicitly engineered to isolate public-facing entry points, backend application logic, and data storage layers across multiple physical Availability Zones.

### Key Highlights:
* **High Availability:** Split across two physical Availability Zones (`us-east-1a` and `us-east-1b`) targeting 99.99% uptime.
* **Zero-Trust Isolation:** Strict tier separation ensuring databases have zero direct paths to or from the public internet.
* **Redundant Outbound Routing:** Independent, localized NAT Gateway architecture to eliminate cross-AZ points of failure.

---

## 🗺️ Architectural Diagram
*(Pro-tip: Draw your architecture using a free tool like Claude, Draw.io, or Lucidchart and insert the image link below)*
![Multi-Tier VPC Diagram](./architecture-diagram/vpc-design.png)

---

## 🔢 Network Address Space & Subnet Strategy
The primary network is allocated a master **`10.0.0.0/16`** CIDR block (65,536 total IP addresses) to support long-term organizational scaling and prevent overlapping IP segments during potential hybrid-cloud peering.

The space is divided into continuous **`/24`** subnets. While standard networking calculations yield 256 addresses per `/24` block, this design accounts for the **5 AWS-reserved IP addresses per subnet** (Network address, VPC Router, AWS DNS, Future Use, and Broadcast Address), resulting in **251 usable host IPs per subnet**.

### Subnet Allocation Matrix

| Subnet Name | Availability Zone | CIDR Block | Usable IPs | Primary Function |
| :--- | :--- | :--- | :--- | :--- |
| `pub-subnet-az1` | `us-east-1a` | `10.0.1.0/24` | 251 | Public ALBs, NAT Gateway 1 |
| `pub-subnet-az2` | `us-east-1b` | `10.0.2.0/24` | 251 | Public ALBs, NAT Gateway 2 |
| `priv-app-subnet-az1`| `us-east-1a` | `10.0.3.0/24` | 251 | Backend Application Nodes |
| `priv-app-subnet-az2`| `us-east-1b` | `10.0.4.0/24` | 251 | Backend Application Nodes |
| `iso-db-subnet-az1` | `us-east-1a` | `10.0.5.0/24` | 251 | Primary Database Instance |
| `iso-db-subnet-az2` | `us-east-1b` | `10.0.6.0/24` | 251 | Failover/Replica Database |

---

## 🔀 Routing Logic & Traffic Engineering
Traffic boundaries within the VPC are strictly policed by custom, software-defined Route Tables rather than a singular default routing environment.

1. **Public Route Table:** Maps all outbound destinations (`0.0.0.0/0`) to an attached AWS Internet Gateway (IGW).
2. **Private Route Tables (AZ-Specific):** Configured with an outbound route (`0.0.0.0/0`) mapping to the local NAT Gateway inside that specific zone. This prevents cross-AZ data dependency and limits the blast radius of a localized data center failure.
3. **Isolated Route Table:** Contains **no route** to the open internet. Traffic is entirely restricted to internal communication (`10.0.0.0/16`).

---

## 🛡️ Deep-Dive Security Posture: SGs vs. NACLs
To enforce a multi-layered security strategy, defensive measures are implemented at both the subnet and resource levels:

* **Network ACLs (Subnet Level):** Act as a stateless firewall guarding the network perimeter. Inbound rules explicitly allow web traffic, while corresponding ephemeral port rules (1024-65535) are mapped to safely process returning packets.
* **Security Groups (Instance Level):** Act as a stateful host firewall wrapping tightly around the virtual servers. For example, the Database Security Group is restricted via *Security Group Peering*, explicitly allowing inbound traffic on port `5432` / `3306` **only** if the request originates from the Application Security Group.

---

## 🧠 Architectural Justifications (Defense Portfolio)
* **Why two NAT Gateways instead of one?** A single NAT Gateway creates a single point of failure and incurs cross-AZ data transfer costs. Deploying dual NAT Gateways guarantees that if one AWS data center fails, the surviving zone retains independent outbound capabilities.
* **Why choose a `/24` subnet size?** It offers an ideal balance for enterprise applications. 251 usable IPs provide more than enough headroom for modern container environments (like Amazon ECS or EKS) to autoscale rapidly during traffic spikes without choking the IP pool.