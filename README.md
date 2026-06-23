# AWS VPC Connectivity Testing

## 📖 Overview

This project focuses on validating the connectivity of a fully configured Amazon VPC environment. The objective was to verify that resources within the VPC can communicate with each other across subnets, and that public-facing resources can reach the internet.

Building on the previous four networking projects, this project puts all the VPC components to the test — including EC2 instances, security groups, network ACLs, and route tables — by running real connectivity commands and troubleshooting issues along the way.

For branding purposes, all resources were named using the **Orange** naming convention.

---

## 🏗️ Architecture

```text
                           Internet
                               │
                               ▼
                     Orange Internet Gateway
                               │
                               ▼
                      Orange Public Route Table
                               │
                               ▼
                    Orange Public Subnet (10.0.0.0/24)
                               │
                               ▼
                    Orange Public Server (EC2)
                    Orange Public Security Group
                               │
                               │  ping / ICMP
                               ▼
                    Orange Private Subnet (10.0.1.0/24)
                               │
                               ▼
                    Orange Private Server (EC2)
                    Orange Private Security Group
                    Orange Private NACL
```

---

## 🎯 Project Objectives

- Connect to a public EC2 instance using EC2 Instance Connect.
- Troubleshoot and resolve security group misconfigurations.
- Test communication between public and private EC2 instances using `ping`.
- Troubleshoot and resolve NACL and security group issues blocking ICMP traffic.
- Verify internet connectivity from a public EC2 instance using `curl`.
- Understand the layered security model of AWS networking.

---

## 🛠️ Resources Used

| Resource | Name |
|-----------|--------|
| VPC | Orange VPC |
| Public Subnet | Orange Public Subnet |
| Private Subnet | Orange Private Subnet |
| Internet Gateway | Orange IG |
| Public Route Table | Orange Public Route Table |
| Private Route Table | Orange Private Route Table |
| Public Security Group | Orange Public Security Group |
| Private Security Group | Orange Private Security Group |
| Public NACL | Orange Public NACL |
| Private NACL | Orange Private NACL |
| Public EC2 Instance | Orange Public Server |
| Private EC2 Instance | Orange Private Server |

---

## ⬆️ Step 1: Connecting to the Public Server

EC2 Instance Connect was used to establish an SSH connection to **Orange Public Server** directly from the AWS Management Console — no manual key pair management required.

### How EC2 Instance Connect Works

- Generates a one-time SSH key pair on your behalf
- Automatically associates the public key with the EC2 instance
- Key expires after ~60 seconds for security

### Issue Encountered

Initial connection failed. Investigation revealed that **Orange Public Security Group** only allowed inbound HTTP traffic (Port 80) but did not allow SSH traffic (Port 22).

### Fix Applied

An inbound rule was added to the security group:

| Type | Protocol | Port | Source |
|------|----------|------|--------|
| SSH | TCP | 22 | 0.0.0.0/0 |

After saving the rule, EC2 Instance Connect connected successfully.

---

## 🤝 Step 2: Testing Connectivity Between EC2 Instances

With access to **Orange Public Server** established, the next step was to test whether it could communicate with **Orange Private Server** using the `ping` command.

### Command Used

```bash
ping <Private-Server-IPv4>
# Example: ping 10.0.1.227
```

### Issue Encountered

Only a single line appeared in the terminal output with no replies — indicating that the ping messages were being sent but not getting through to the private server.

### Root Cause

Two separate issues were blocking ICMP (ping) traffic:

**1. Orange Private NACL** — denied all inbound and outbound traffic by default (custom NACLs block everything until rules are added).

**2. Orange Private Security Group** — did not allow inbound ICMP traffic.

### Fix Applied

**Orange Private NACL — Inbound Rule Added:**

| Rule # | Type | Source | Action |
|---------|------|---------|--------|
| 100 | All ICMP - IPv4 | 10.0.0.0/24 | Allow |

**Orange Private NACL — Outbound Rule Added:**

| Rule # | Type | Destination | Action |
|---------|------|------------|--------|
| 100 | All ICMP - IPv4 | 10.0.0.0/24 | Allow |

**Orange Private Security Group — Inbound Rule Added:**

| Type | Protocol | Source |
|------|----------|--------|
| All ICMP - IPv4 | ICMP | Orange Public Security Group |

### Result

After applying the fixes, multiple ping replies appeared in the terminal — confirming successful communication between the public and private servers.

```text
64 bytes from 10.0.1.227: icmp_seq=1 ttl=127 time=0.45 ms
64 bytes from 10.0.1.227: icmp_seq=2 ttl=127 time=0.43 ms
64 bytes from 10.0.1.227: icmp_seq=3 ttl=127 time=0.41 ms
```

---

## 🛜 Step 3: Testing Internet Connectivity

With server-to-server communication confirmed, internet access from the public server was validated using `curl`.

### Commands Used

```bash
# Test basic internet connectivity
curl example.com

# Test connectivity to NextWork
curl learn.nextwork.org

# Fetch full HTML content
curl https://learn.nextwork.org/projects/aws-host-a-website-on-s3
```

### Results

| Command | Result |
|---------|--------|
| `curl example.com` | Returned raw HTML of example.com ✅ |
| `curl learn.nextwork.org` | Returned a redirect (Found) response ✅ |
| `curl https://learn.nextwork.org/projects/...` | Returned full HTML content of the NextWork web app ✅ |

This confirmed that **Orange Public Server** can successfully reach the public internet — made possible by the Internet Gateway and Public Route Table configured in earlier projects.

---

## 🔍 Troubleshooting Summary

| Issue | Root Cause | Fix |
|-------|-----------|-----|
| EC2 Instance Connect failed | SSH (Port 22) not allowed in Public Security Group | Added SSH inbound rule |
| Ping to Private Server failed | Private NACL denying all traffic | Added ICMP allow rules to Private NACL |
| Ping to Private Server failed | Private Security Group not allowing ICMP | Added ICMP inbound rule to Private Security Group |

---

## 🔒 Security Design

This project reinforced the AWS **layered security model**:

| Layer | Component | Scope |
|-------|-----------|-------|
| 1st | Route Table | Subnet-level traffic direction |
| 2nd | Network ACL | Subnet-level stateless firewall |
| 3rd | Security Group | Instance-level stateful firewall |

Traffic must pass through all three layers to reach a resource — each layer provides an independent checkpoint.

### Key Difference: NACLs vs Security Groups

| Feature | Network ACL | Security Group |
|---------|------------|---------------|
| Scope | Subnet level | Instance level |
| State | Stateless | Stateful |
| Default (custom) | Deny all | Allow all outbound |
| Rule evaluation | By rule number order | All rules evaluated |

---

## 🔄 Traffic Flow — Full Picture

### User → Public Server

```text
Internet
   ↓
Orange Internet Gateway
   ↓
Orange Public Route Table
   ↓
Orange Public NACL (subnet-level check)
   ↓
Orange Public Security Group (instance-level check)
   ↓
Orange Public Server (EC2)
```

### Public Server → Private Server

```text
Orange Public Server
   ↓
Orange Private NACL (ICMP allowed from 10.0.0.0/24)
   ↓
Orange Private Security Group (ICMP allowed from Public SG)
   ↓
Orange Private Server (EC2)
```

### Public Server → Internet

```text
Orange Public Server
   ↓
Orange Public Route Table (0.0.0.0/0 → Orange IG)
   ↓
Orange Internet Gateway
   ↓
Internet
```

---

## 📚 Key Concepts Learned

### EC2 Instance Connect
A managed SSH access method that generates temporary one-time key pairs, removing the need to manually handle SSH key management.

### ping (ICMP)
A network diagnostic tool used to test whether one host can reach another. Uses ICMP echo request and reply messages.

### curl
A command-line tool for transferring data to or from a server. Used here to verify internet access by fetching HTML content from external websites.

### Stateful vs Stateless Firewalls
- **Security Groups (stateful):** Return traffic is automatically allowed without needing an explicit outbound rule.
- **Network ACLs (stateless):** Both inbound and outbound rules must be explicitly defined, since return traffic is not automatically permitted.

---

## 🎓 Lessons Learned

- A security group that only allows HTTP traffic will block EC2 Instance Connect, which requires SSH (Port 22).
- Custom Network ACLs deny all traffic by default — explicit allow rules must be added for each traffic type.
- ICMP traffic (used by `ping`) must be allowed at both the NACL level and the security group level.
- Security groups can reference other security groups as a source, enabling more granular and precise access control compared to NACLs.
- `curl` is a practical tool for confirming that a VPC's internet route is functioning correctly.
- Troubleshooting connectivity issues requires checking all three layers: route tables, NACLs, and security groups.

---

## 🚀 Skills Demonstrated

- EC2 Instance Connect Configuration
- SSH Access Troubleshooting
- Network ACL Rule Management
- Security Group Administration
- ICMP / Ping Testing
- curl-based Connectivity Verification
- AWS Layered Security Model
- Cloud Network Troubleshooting
- Amazon VPC Administration

---

## 🧹 Cleanup

After completing the project, all resources were deleted to prevent unnecessary AWS charges:

- EC2 Instances (Public and Private Servers)
- VPC (and all associated resources)
- Subnets
- Route Tables
- Internet Gateway
- Security Groups
- Network ACLs

---

## 📌 Technologies Used

- Amazon Web Services (AWS)
- Amazon VPC
- Amazon EC2
- EC2 Instance Connect
- Security Groups
- Network ACLs
- Route Tables
- Internet Gateway
- Linux Terminal (ping, curl)

---

## 🌟 Real-World Use Case

This connectivity testing workflow mirrors what cloud engineers do in production environments:

- **EC2 Instance Connect** is used for secure, auditable access to servers without managing long-lived SSH keys.
- **ping** is a first-line diagnostic tool for verifying network paths between services.
- **curl** is widely used in DevOps pipelines and health checks to confirm that endpoints are reachable and returning expected responses.

---

### Author

**Khaled Ashraf**

Computer Science Graduate | Cloud & DevOps Enthusiast
