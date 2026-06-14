# AWS Security Groups and Network ACLs

## Objective

The objective of this assignment is to understand and configure Security Groups and Network ACLs in an AWS Virtual Private Cloud (VPC) environment.

---

## Network Architecture

Internet
|
v
Internet Gateway
|
v
Public Subnet
|
v
EC2 Instance
|
+-- Security Group
| |
| +-- SSH (22)
| +-- HTTP (80)
|
+-- Network ACL
|
+-- Allow SSH (22)
+-- Allow HTTP (80)

---

## Security Group Configuration

### Inbound Rules

| Type | Port | Source |
|--------|--------|--------|
| SSH | 22 | My IP |
| HTTP | 80 | 0.0.0.0/0 |

### Outbound Rules

| Type | Port |
|--------|--------|
| All Traffic | All |

---

## Network ACL Configuration

### Inbound Rules

| Rule No. | Type | Port | Source |
|-----------|--------|--------|--------|
| 100 | SSH | 22 | My IP |
| 110 | HTTP | 80 | 0.0.0.0/0 |

### Outbound Rules

| Rule No. | Type | Port | Destination |
|-----------|--------|--------|-------------|
| 100 | ALL Traffic | ALL | 0.0.0.0/0 |

---

## Justification

SSH Port 22 is used for secure remote login.

HTTP Port 80 is used for web traffic.

Security Groups provide instance-level security.

Network ACLs provide subnet-level security.

---

## Conclusion

This assignment demonstrates the use of Security Groups and Network ACLs for securing AWS resources within a VPC.

## Architecture Diagram

![Architecture](architecture-diagram.png)
