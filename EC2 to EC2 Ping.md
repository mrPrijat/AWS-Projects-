# EC2 to EC2 Ping in a VPC Private Subnet — Lab Report

**Author:** Pari
**Region used:** Asia Pacific (Hyderabad) `ap-south-2`
**Date:** December 2026
**Category:** AWS Networking — VPC, Subnets, Security Groups, ICMP


---

## Table of Contents

1. [Objective](#1-objective)
2. [Concept in One Line](#2-concept-in-one-line)
3. [Architecture](#3-architecture)
4. [Key Concepts](#4-key-concepts)
5. [Resources Created](#5-resources-created)
6. [Step-by-Step Implementation](#6-step-by-step-implementation)
7. [Testing](#7-testing)
8. [Negative Test — Proving the Security Group Controls Ping](#8-negative-test--proving-the-security-group-controls-ping)
9. [Issue Faced During the Lab](#9-issue-faced-during-the-lab)
10. [Troubleshooting Guide](#10-troubleshooting-guide)
11. [Variation — Same Lab in a Public Subnet](#11-variation--same-lab-in-a-public-subnet)
12. [Ping on Private IP vs Public IP](#12-ping-on-private-ip-vs-public-ip)
13. [Cost](#13-cost)
14. [Cleanup](#14-cleanup)
15. [Conclusion](#15-conclusion)

---

## 1. Objective

Launch **two EC2 instances inside the same private subnet** of a custom VPC and verify that they can send successful **ping (ICMP)** requests to each other using their **private IP addresses**, without any internet access.

---

## 2. Concept in One Line

Two rooms in the same house with no front door can still talk to each other — the VPC **local route** is the hallway, and the **Security Group** decides whether the conversation is allowed.

---

## 3. Architecture

```mermaid
flowchart TB
    subgraph VPC["VPC 10.0.0.0/16 (no Internet Gateway)"]
        subgraph PS["Private Subnet 10.0.1.0/24"]
            A["server-A<br/>10.0.1.10"]
            B["server-B<br/>10.0.1.20"]
            E["EC2 Instance Connect<br/>Endpoint"]
        end
    end
    U["You (AWS Console)"] -->|"Login via endpoint"| E
    E -->|"SSH 22"| A
    A <-->|"ICMP Ping"| B
```

**Route table (main):**

| Destination | Target | Meaning |
|---|---|---|
| `10.0.0.0/16` | `local` | Any IP inside the VPC is reachable directly |

There is **no** `0.0.0.0/0` route, so the subnet has no internet access — this is what makes it private.

---

## 4. Key Concepts

| Term | Explanation |
|---|---|
| **VPC** | Your own isolated network inside AWS |
| **Private subnet** | A subnet with no route to an Internet Gateway |
| **Local route** | Automatic route that connects every subnet inside a VPC |
| **ICMP** | The protocol used by `ping`; it has no ports, unlike TCP/UDP |
| **Security Group** | Stateful, instance-level firewall; inbound is denied by default |
| **Network ACL** | Stateless, subnet-level firewall; the default NACL allows everything |
| **EC2 Instance Connect Endpoint (EIC Endpoint)** | Lets you SSH into private-subnet instances from the console without a public IP, bastion host or NAT |

> **Why ping fails by default:** a Security Group denies all inbound traffic unless a rule allows it. ICMP must be explicitly allowed.

---

## 5. Resources Created

| Resource | Name | Configuration |
|---|---|---|
| VPC | `ping-lab-vpc` | `10.0.0.0/16` |
| Subnet | `private-subnet-1` | `10.0.1.0/24`, single AZ |
| Security Group | `ping-lab-sg` | ICMP + SSH from `10.0.0.0/16` |
| EC2 instance | `server-A` | Amazon Linux 2023, `t3.micro`, no public IP |
| EC2 instance | `server-B` | Amazon Linux 2023, `t3.micro`, no public IP |
| VPC Endpoint | EC2 Instance Connect Endpoint | In `private-subnet-1` |

---

## 6. Step-by-Step Implementation

### Step 1 — Create the VPC

1. **VPC Console → Your VPCs → Create VPC**
2. Resources to create: **VPC only**
3. Name: `ping-lab-vpc`
4. IPv4 CIDR: `10.0.0.0/16`
5. **Create VPC**

### Step 2 — Create the Private Subnet

1. **Subnets → Create subnet**
2. VPC: `ping-lab-vpc`
3. Name: `private-subnet-1`
4. Availability Zone: `ap-south-2a`
5. IPv4 CIDR: `10.0.1.0/24`
6. **Create subnet**

> Do **not** create or attach an Internet Gateway.

### Step 3 — Create the Security Group

1. **EC2 → Security Groups → Create security group**
2. Name: `ping-lab-sg`, VPC: `ping-lab-vpc`
3. Inbound rules:

| Type | Protocol | Port | Source | Purpose |
|---|---|---|---|---|
| All ICMP - IPv4 | ICMP | All | `10.0.0.0/16` | Allow ping inside the VPC |
| SSH | TCP | 22 | `10.0.0.0/16` | Allow login through the EIC Endpoint |

4. Outbound: keep default (all traffic allowed).

### Step 4 — Launch Two EC2 Instances

| Setting | Value |
|---|---|
| AMI | Amazon Linux 2023 |
| Instance type | `t3.micro` |
| Key pair | Optional (EIC Endpoint pushes a temporary key) |
| VPC | `ping-lab-vpc` |
| Subnet | `private-subnet-1` |
| Auto-assign public IP | **Disable** |
| Security group | `ping-lab-sg` |
| Number of instances | `2` |

After launch, rename them `server-A` and `server-B` and note both **private IPv4 addresses**.

### Step 5 — Create the EC2 Instance Connect Endpoint

1. **VPC → Endpoints → Create endpoint**
2. Type: **EC2 Instance Connect Endpoint**
3. VPC: `ping-lab-vpc`
4. Security group: `ping-lab-sg`
5. Subnet: `private-subnet-1`
6. **Create endpoint**
7. Wait until the state is **Available** (a few minutes).

### Step 6 — Connect to server-A

1. **EC2 → select server-A → Connect**
2. Choose **EC2 Instance Connect Endpoint** (Private subnet access)
3. Select the endpoint
4. Username:

| AMI | Username |
|---|---|
| Amazon Linux 2023 | `ec2-user` |
| Ubuntu | `ubuntu` |

5. **Connect**

---

## 7. Testing

### From server-A → server-B

```bash
ping -c 4 <server-B-private-ip>
```

### From server-B → server-A

```bash
ping -c 4 <server-A-private-ip>
```

### Expected Output

```text
PING 10.0.1.20 (10.0.1.20) 56(84) bytes of data.
64 bytes from 10.0.1.20: icmp_seq=1 ttl=127 time=0.5 ms
64 bytes from 10.0.1.20: icmp_seq=2 ttl=127 time=0.4 ms
64 bytes from 10.0.1.20: icmp_seq=3 ttl=127 time=0.4 ms
64 bytes from 10.0.1.20: icmp_seq=4 ttl=127 time=0.4 ms

--- 10.0.1.20 ping statistics ---
4 packets transmitted, 4 received, 0% packet loss
```

### Result Table

| Test | Expected | Result |
|---|---|---|
| server-A → server-B ping | 0% packet loss | ✅ |
| server-B → server-A ping | 0% packet loss | ✅ |
| Internet access (`ping 8.8.8.8`) | Fails — no IGW/NAT | ❌ (expected) |

---

## 8. Negative Test — Proving the Security Group Controls Ping

| Action | Result |
|---|---|
| Remove the **All ICMP - IPv4** inbound rule | `100% packet loss` |
| Add the rule back | Ping works again |

**Conclusion:** routing alone is not enough — the Security Group must explicitly allow ICMP.

---

## 9. Issue Faced During the Lab

| Item | Detail |
|---|---|
| **Symptom** | The **Connect** button was disabled on the *Connect to instance* page |
| **Screen showed** | Endpoint `eice-01e5af4a05f0e0c91 (create-in-progress)` |
| **Cause** | The EC2 Instance Connect Endpoint was still being created |
| **Fix** | Waited a few minutes and clicked the refresh button until the endpoint became **Available**; then **Connect** became active |
| **Lesson** | Always confirm the endpoint state in **VPC → Endpoints** before connecting |

---

## 10. Troubleshooting Guide

| Problem | Likely Cause | Fix |
|---|---|---|
| Ping times out | No ICMP inbound rule | Add **All ICMP - IPv4** from `10.0.0.0/16` |
| Connect button disabled | Endpoint not **Available** | Wait and refresh |
| Connection fails after Connect | Wrong username | `ec2-user` for Amazon Linux, `ubuntu` for Ubuntu |
| Connection fails | No SSH rule for the endpoint | Allow TCP 22 from the VPC CIDR |
| Ping fails with custom NACL | NACL blocks ICMP | Allow ICMP inbound **and** outbound (NACLs are stateless) |
| Wrong IP used | Public IP used | Use the **private IP** |

---

## 11. Variation — Same Lab in a Public Subnet

The ping works the same way; only the **login method** changes.

| Requirement | Private Subnet | Public Subnet |
|---|---|---|
| Internet Gateway | Not needed | Required |
| Route `0.0.0.0/0 → IGW` | No | Yes |
| Public IP on instance | No | Yes |
| Login method | EC2 Instance Connect **Endpoint** | EC2 Instance Connect or normal SSH |
| ICMP rule source | `10.0.0.0/16` | `10.0.0.0/16` |
| Ping target | Private IP | Private IP |

---

## 12. Ping on Private IP vs Public IP

Ping works on **both** private and public IPs, as long as ICMP is allowed along the path.

| Target | Works When |
|---|---|
| **Private IP** | Machines are in the same network, or connected via VPN, VPC Peering or Transit Gateway |
| **Public IP** | ICMP is allowed by the firewall/Security Group and the source has internet access |

**AWS detail:** if one instance pings another instance's **public IP**, the traffic leaves through the Internet Gateway, so the Security Group must allow ICMP from the **sender's public IP** — the `10.0.0.0/16` rule will not match.

**Real world:** many servers and companies block ICMP for security, so a failed ping does not always mean a server is down.

---

## 13. Cost

| Resource | Cost Note |
|---|---|
| VPC, subnet, route table, Security Group | Free |
| EC2 Instance Connect Endpoint | No additional charge per AWS documentation (verify on the AWS pricing page) |
| `t3.micro` instances | Free Tier eligible within limits; otherwise billed per hour |
| Data transfer within the same AZ via private IP | Free |

---

## 14. Cleanup

Delete resources in this order:

1. Terminate `server-A` and `server-B`
2. Delete the EC2 Instance Connect Endpoint
3. Delete `ping-lab-sg`
4. Delete `private-subnet-1`
5. Delete `ping-lab-vpc`

---

## 15. Conclusion

- Instances in the same VPC communicate through the automatic **local route** — no Internet Gateway or NAT is required.
- **Security Groups** are the deciding factor for ping; ICMP must be explicitly allowed.
- **EC2 Instance Connect Endpoint** provides secure console access to private instances without public IPs or bastion hosts.
- The endpoint must be in the **Available** state before connecting.
