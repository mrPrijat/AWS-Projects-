# EC2 Web Server Behind AWS Network Firewall — Lab Report

**Author:** Pari
**Region used:** Asia Pacific (Hyderabad) `ap-south-2`
**Date:** December 2026
**Category:** AWS Network Security — VPC, AWS Network Firewall, Suricata Rules, CloudWatch Logging

***

## Table of Contents

1. [Objective](#1-objective)
2. [What Is AWS Network Firewall](#2-what-is-aws-network-firewall)
3. [Security Group vs Network Firewall](#3-security-group-vs-network-firewall)
4. [Architecture](#4-architecture)
5. [Resources Created](#5-resources-created)
6. [Phase 1 — Build the Web Server Without the Firewall](#6-phase-1--build-the-web-server-without-the-firewall)
7. [Phase 2 — Add the Enterprise Firewall](#7-phase-2--add-the-enterprise-firewall)
8. [Phase 3 — Testing](#8-phase-3--testing)
9. [Understanding the Rules](#9-understanding-the-rules)
10. [Troubleshooting Guide](#10-troubleshooting-guide)
11. [Can the Firewall Handle DDoS and Other Attacks?](#11-can-the-firewall-handle-ddos-and-other-attacks)
12. [DDoS Protection for Small Enterprises](#12-ddos-protection-for-small-enterprises)
13. [Cost](#13-cost)
14. [Cleanup](#14-cleanup)
15. [Conclusion](#15-conclusion)

***

## 1. Objective

Deploy an **EC2 web server (Apache, HTTP port 80)** inside a VPC and place an **enterprise-style firewall (AWS Network Firewall)** in front of it, so that:

* **HTTP** traffic is **allowed**

* **SSH** and **ping** are **blocked**, even though the Security Group allows them

* Everything not explicitly allowed is **denied by default**

* Every blocked attempt is **logged** to CloudWatch

***

## 2. What Is AWS Network Firewall

A **managed, stateful network firewall** that inspects every packet entering or leaving a VPC using **Suricata-compatible rules**.

**Analogy:** a Security Group is the lock on each room's door; AWS Network Firewall is the security guard at the building's main gate who checks everyone coming in or going out.

### Objective of the Firewall

1. Act as a **single security checkpoint** for the whole VPC
2. **Allow only what is needed** (HTTP to the web server)
3. **Block everything else** (default deny)
4. **Log** blocked attempts for auditing
5. Provide deep packet inspection, domain filtering and intrusion prevention (IPS)

***

## 3. Security Group vs Network Firewall

| Feature              | Security Group                | AWS Network Firewall                        |
| -------------------- | ----------------------------- | ------------------------------------------- |
| Scope                | One instance (ENI)            | Entire VPC / subnets                        |
| Rule type            | Allow only                    | Allow, drop, alert, reject                  |
| Inspection depth     | IP, port, protocol            | Full packet, protocols, domains, signatures |
| Intrusion prevention | No                            | Yes                                         |
| Domain filtering     | No                            | Yes                                         |
| Central logging      | No (VPC Flow Logs separately) | Yes (alert and flow logs)                   |
| Cost                 | Free                          | Paid per endpoint-hour and per GB           |

***

## 4. Architecture

```mermaid
flowchart TB
    I["Internet"] --> IGW["Internet Gateway<br/>Edge route table:<br/>10.0.1.0/24 → Firewall endpoint"]
    subgraph VPC["VPC 10.0.0.0/16 — single AZ"]
        subgraph FS["Firewall Subnet 10.0.0.0/28"]
            FW["AWS Network Firewall<br/>endpoint (vpce-xxxx)"]
        end
        subgraph WS["Web Subnet 10.0.1.0/24"]
            EC2["EC2 Web Server<br/>Apache :80"]
        end
    end
    IGW <--> FW
    FW <--> EC2
    FW -.-> CW["CloudWatch Logs<br/>/aws/network-firewall/alert"]
```

### Traffic Path

| Direction | Path                                         |
| --------- | -------------------------------------------- |
| Inbound   | Internet → IGW → **Firewall endpoint** → EC2 |
| Outbound  | EC2 → **Firewall endpoint** → IGW → Internet |

> **Important:** the firewall subnet and the web subnet must be in the **same Availability Zone**. Otherwise traffic takes different paths in each direction (asymmetric routing) and the stateful firewall drops it.

***

## 5. Resources Created

| Resource         | Name                          | Configuration                         |
| ---------------- | ----------------------------- | ------------------------------------- |
| VPC              | `fw-lab-vpc`                  | `10.0.0.0/16`                         |
| Internet Gateway | `fw-lab-igw`                  | Attached to `fw-lab-vpc`              |
| Subnet           | `firewall-subnet`             | `10.0.0.0/28`, `ap-south-2a`          |
| Subnet           | `web-subnet`                  | `10.0.1.0/24`, `ap-south-2a`          |
| Route table      | `web-rt`                      | Associated with `web-subnet`          |
| Route table      | `firewall-rt`                 | Associated with `firewall-subnet`     |
| Route table      | `igw-ingress-rt`              | Edge-associated with `fw-lab-igw`     |
| Security Group   | `web-sg`                      | HTTP, SSH, ICMP open (lab only)       |
| EC2              | Web server                    | Amazon Linux 2023, `t3.micro`, Apache |
| Rule group       | `web-rules`                   | Stateful, Suricata, strict order      |
| Firewall policy  | `web-policy`                  | Default deny                          |
| Firewall         | `fw-lab-firewall`             | In `firewall-subnet`                  |
| Log group        | `/aws/network-firewall/alert` | CloudWatch Logs                       |

***

## 6. Phase 1 — Build the Web Server Without the Firewall

### Step 1 — Create the VPC and Internet Gateway

1. **VPC Console → Create VPC → VPC only**

   * Name: `fw-lab-vpc`

   * CIDR: `10.0.0.0/16`
2. **Internet Gateways → Create** → `fw-lab-igw` → **Attach to VPC** → `fw-lab-vpc`

### Step 2 — Create Two Subnets (Same AZ)

| Name              | CIDR          | AZ            |
| ----------------- | ------------- | ------------- |
| `firewall-subnet` | `10.0.0.0/28` | `ap-south-2a` |
| `web-subnet`      | `10.0.1.0/24` | `ap-south-2a` |

### Step 3 — Temporary Route for the Web Subnet

1. Create route table `web-rt`
2. Add route: `0.0.0.0/0 → fw-lab-igw`
3. Associate with `web-subnet`

### Step 4 — Create Security Group `web-sg`

| Type            | Port | Source      | Purpose                     |
| --------------- | ---- | ----------- | --------------------------- |
| HTTP            | 80   | `0.0.0.0/0` | Website access              |
| SSH             | 22   | `0.0.0.0/0` | Opened **for the lab only** |
| All ICMP - IPv4 | All  | `0.0.0.0/0` | Opened **for the lab only** |

> SSH and ICMP are deliberately open so the lab can prove that the **firewall** blocks them even when the Security Group allows them. Never do this in production.

### Step 5 — Launch the EC2 Web Server

| Setting               | Value             |
| --------------------- | ----------------- |
| AMI                   | Amazon Linux 2023 |
| Instance type         | `t3.micro`        |
| Subnet                | `web-subnet`      |
| Auto-assign public IP | **Enable**        |
| Security group        | `web-sg`          |

**User data** (Advanced details):

```bash
#!/bin/bash
dnf install -y httpd
echo "<h1>Hello from $(hostname -f)</h1>" > /var/www/html/index.html
systemctl enable --now httpd
```

### Step 6 — Baseline Test (Before Firewall)

From your PC (PowerShell):

```powershell
curl.exe http://<EC2-PUBLIC-IP>
ping <EC2-PUBLIC-IP>
Test-NetConnection <EC2-PUBLIC-IP> -Port 22
```

| Test        | Expected Result           |
| ----------- | ------------------------- |
| HTTP        | Web page returned         |
| Ping        | Replies received          |
| SSH port 22 | `TcpTestSucceeded : True` |

***

## 7. Phase 2 — Add the Enterprise Firewall

### Step 7 — Create the Stateful Rule Group

1. **VPC Console → Network Firewall → Network Firewall rule groups → Create rule group**
2. Type: **Stateful rule group**
3. Format: **Suricata compatible rule source**
4. Rule evaluation order: **Strict order**
5. Name: `web-rules`, Capacity: `100`
6. Rules:

```text
drop tcp any any -> 10.0.1.0/24 22 (msg:"Block SSH from internet"; sid:1000001; rev:1;)
drop icmp any any -> 10.0.1.0/24 any (msg:"Block ping"; sid:1000002; rev:1;)
pass tcp any any -> 10.0.1.0/24 80 (msg:"Allow inbound HTTP"; flow:to_server; sid:1000003; rev:1;)
pass tcp 10.0.1.0/24 any -> any [80,443] (msg:"Allow server updates"; flow:to_server; sid:1000004; rev:1;)
```

### Step 8 — Create the Firewall Policy

| Setting                                       | Value                                        |
| --------------------------------------------- | -------------------------------------------- |
| Name                                          | `web-policy`                                 |
| Stateful rule order                           | **Strict order**                             |
| Stateful default actions                      | **Drop established** + **Alert established** |
| Stateless default action (full packets)       | Forward to stateful rule groups              |
| Stateless default action (fragmented packets) | Forward to stateful rule groups              |
| Rule group                                    | `web-rules`                                  |

> **Drop established** = default deny. Anything not explicitly passed by a rule is dropped — the enterprise standard.

### Step 9 — Create the Firewall

1. **Firewalls → Create firewall**
2. Name: `fw-lab-firewall`
3. VPC: `fw-lab-vpc`
4. Subnet: `firewall-subnet`
5. Policy: `web-policy`
6. Wait until status is **Ready**
7. Note the **firewall endpoint ID** (`vpce-xxxx`)

### Step 10 — Enable Logging

1. Firewall → **Firewall details → Logging → Edit**
2. Log type: **Alert**
3. Destination: **CloudWatch Logs** → `/aws/network-firewall/alert`

### Step 11 — Route All Traffic Through the Firewall

| Route Table            | Destination   | Target                                       | Association                         |
| ---------------------- | ------------- | -------------------------------------------- | ----------------------------------- |
| `firewall-rt` (new)    | `0.0.0.0/0`   | `fw-lab-igw`                                 | `firewall-subnet`                   |
| `web-rt` (edit)        | `0.0.0.0/0`   | Gateway Load Balancer Endpoint → `vpce-xxxx` | `web-subnet`                        |
| `igw-ingress-rt` (new) | `10.0.1.0/24` | Gateway Load Balancer Endpoint → `vpce-xxxx` | **Edge association** → `fw-lab-igw` |

**Edge association steps:** select `igw-ingress-rt` → **Edge associations** tab → **Edit edge associations** → select `fw-lab-igw` → **Save**.

***

## 8. Phase 3 — Testing

### Commands (PowerShell)

```powershell
curl.exe http://<EC2-PUBLIC-IP>
ping <EC2-PUBLIC-IP>
Test-NetConnection <EC2-PUBLIC-IP> -Port 22
```

### Before vs After

| Test           | Before Firewall | After Firewall           | Blocked By         |
| -------------- | --------------- | ------------------------ | ------------------ |
| HTTP (80)      | ✅ Works         | ✅ Works                  | —                  |
| Ping (ICMP)    | ✅ Works         | ❌ Blocked                | Rule `sid:1000002` |
| SSH (22)       | ✅ Open          | ❌ Blocked                | Rule `sid:1000001` |
| Any other port | Blocked by SG   | Blocked by firewall + SG | Default deny       |

### Verify in CloudWatch Logs

**CloudWatch → Log groups →** **`/aws/network-firewall/alert`**

Look for entries showing:

* `"action": "blocked"`

* `"signature": "Block SSH from internet"` or `"Block ping"`

* Your public IP as the source

This proves the **firewall**, not the Security Group, blocked the traffic.

***

## 9. Understanding the Rules

### Suricata Rule Structure

```text
action  protocol  source  src_port  ->  destination  dst_port  (options)
drop    tcp       any     any       ->  10.0.1.0/24  22        (msg:"..."; sid:1000001; rev:1;)
```

| Part             | Meaning                                                      |
| ---------------- | ------------------------------------------------------------ |
| `action`         | `pass`, `drop`, `alert` or `reject`                          |
| `protocol`       | `tcp`, `udp`, `icmp`, `http`, `tls`, etc.                    |
| `->`             | Direction of traffic                                         |
| `msg`            | Text shown in logs                                           |
| `flow:to_server` | Matches traffic going toward the server side of a connection |
| `sid`            | Unique rule ID                                               |
| `rev`            | Rule revision number                                         |

### Rule-by-Rule Explanation

| SID     | Action | What It Does                                                  |
| ------- | ------ | ------------------------------------------------------------- |
| 1000001 | drop   | Blocks SSH from anywhere to the web subnet                    |
| 1000002 | drop   | Blocks ping to the web subnet                                 |
| 1000003 | pass   | Allows HTTP requests to the web server                        |
| 1000004 | pass   | Allows the server to reach the internet on 80/443 for updates |

### Strict Order

Rules are evaluated **top to bottom**; the **first match wins**. Traffic matching no rule falls to the **default action** (drop).

***

## 10. Troubleshooting Guide

| Problem                                   | Likely Cause                                      | Fix                                               |
| ----------------------------------------- | ------------------------------------------------- | ------------------------------------------------- |
| Website stops working after routing       | Missing IGW edge route or wrong target            | Check `igw-ingress-rt` route and edge association |
| Website times out                         | Firewall subnet and web subnet in different AZs   | Recreate subnets in the same AZ                   |
| Firewall endpoint not selectable in route | Firewall not **Ready**                            | Wait, then refresh                                |
| `dnf install` fails                       | Outbound 80/443 not allowed                       | Check rule `sid:1000004`                          |
| No logs in CloudWatch                     | Logging not enabled                               | Enable **Alert** logs on the firewall             |
| Everything is blocked                     | Policy not in strict order, or pass rules missing | Recheck the policy and rule group settings        |

***

## 11. Can the Firewall Handle DDoS and Other Attacks?

**Partly.** AWS Network Firewall is built for **traffic filtering and intrusion prevention**, **not DDoS protection**.

| Threat                             | Handled?   | How                                             |
| ---------------------------------- | ---------- | ----------------------------------------------- |
| Unauthorized ports (SSH, RDP)      | ✅          | Stateful drop rules                             |
| Known exploits and malware traffic | ✅          | IPS signatures (AWS managed threat rule groups) |
| Malicious domains                  | ✅          | Domain allow/deny lists                         |
| Data exfiltration                  | ✅          | Egress filtering                                |
| Large DDoS floods                  | ❌          | Not designed for it                             |
| Web attacks (SQL injection, XSS)   | ⚠️ Limited | Use AWS WAF                                     |

### AWS Services for Other Attacks

| Attack                                         | AWS Service                                   |
| ---------------------------------------------- | --------------------------------------------- |
| Layer 3/4 DDoS (SYN floods, UDP floods)        | **AWS Shield Standard** — free and automatic  |
| Large or targeted DDoS with expert response    | **AWS Shield Advanced** — paid                |
| Layer 7 attacks (SQLi, XSS, bots, HTTP floods) | **AWS WAF** on CloudFront, ALB or API Gateway |
| Absorbing traffic at the edge                  | **Amazon CloudFront**                         |

### Enterprise Defense in Depth

```text
Internet → CloudFront + Shield → WAF → ALB → Network Firewall → Security Group → EC2
```

During a DDoS flood, Network Firewall would still **process — and bill for — every GB of attack traffic**, so it should never be the only layer.

***

## 12. DDoS Protection for Small Enterprises

Most small enterprises use a **CDN-based DDoS service** rather than their own hardware:

* **Cloudflare** (Free or Pro plan) — the most common choice

* **AWS Shield Standard + CloudFront + WAF** — for AWS-hosted sites

* **ISP-provided DDoS protection** — for office internet links

### Approximate Pricing

> These are approximate list prices and may have changed. Verify on the official pricing pages before planning a budget.

| Option              | Approximate Cost                                             |
| ------------------- | ------------------------------------------------------------ |
| Cloudflare Free     | \$0                                                          |
| Cloudflare Pro      | \~\$20–25 / month                                            |
| Cloudflare Business | \~\$200 / month                                              |
| AWS Shield Standard | Free                                                         |
| AWS WAF             | \~$5 / month per web ACL + $1 per rule + per-request charges |
| AWS Shield Advanced | \~\$3,000 / month with a 1-year commitment                   |
| ISP DDoS protection | Varies by provider                                           |

***

## 13. Cost

| Resource                                        | Cost Note                                                                                   |
| ----------------------------------------------- | ------------------------------------------------------------------------------------------- |
| VPC, subnets, route tables, IGW, Security Group | Free                                                                                        |
| EC2 `t3.micro`                                  | Free Tier eligible within limits                                                            |
| **AWS Network Firewall**                        | **Not Free Tier** — billed per endpoint-hour plus per GB processed (check regional pricing) |
| CloudWatch Logs                                 | Charged per GB ingested and stored beyond the free tier                                     |
| Public IPv4 address                             | AWS charges hourly for public IPv4 addresses                                                |

> Delete the firewall immediately after the lab to avoid ongoing charges.

***

## 14. Cleanup

Delete resources in this order:

1. Delete the firewall `fw-lab-firewall` (takes a few minutes)
2. Delete route tables `igw-ingress-rt` and `firewall-rt`
3. Terminate the EC2 web server
4. Delete the firewall policy `web-policy`, then the rule group `web-rules`
5. Delete Security Group `web-sg`
6. Detach and delete `fw-lab-igw`
7. Delete subnets, then `fw-lab-vpc`
8. Delete the CloudWatch log group `/aws/network-firewall/alert`

***

## 15. Conclusion

* **AWS Network Firewall** provides a central, VPC-wide checkpoint with **default-deny** behavior, similar to an enterprise perimeter firewall.

* Traffic is forced through the firewall using **three route tables**, including an **IGW edge association** for inbound traffic.

* The lab proved that the firewall **blocked SSH and ping** even though the **Security Group allowed them**, while **HTTP continued to work**.

* **CloudWatch alert logs** provide an audit trail of every blocked attempt.

* Network Firewall is **not a DDoS solution**; real-world designs combine **Shield, WAF, CloudFront, Network Firewall and Security Groups** for defense in depth.
