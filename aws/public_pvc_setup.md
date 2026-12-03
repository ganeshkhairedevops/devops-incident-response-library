# 🌐 AWS Public VPC Setup with EC2

## 📌 Task Overview

Set up a public VPC with a subnet and launch an EC2 instance accessible over the internet via SSH.

---

# 🏗️ Resources Created

| Resource | Name |
|---------|------|
| VPC | datacenter-pub-vpc |
| Subnet | datacenter-pub-subnet |
| Internet Gateway | datacenter-igw |
| Route Table | datacenter-rt |
| Security Group | datacenter-sg |
| EC2 Instance | datacenter-pub-ec2 |

---

# 🚀 Step-by-Step Implementation

## 1. Create VPC
Go to:

VPC → Your VPCs → Create VPC
- Name: `datacenter-pub-vpc`  
- IPv4 CIDR: `10.0.0.0/16`  

Click Create VPC

---

## 2. Create Subnet
Go to:

VPC → Subnets → Create Subnet
- VPC: `datacenter-pub-vpc`
- Name: `datacenter-pub-subnet`  
- CIDR: `10.0.1.0/24`  
- AZ: `us-east-1a`  

Click Create Subnet

Enable:
- Auto-assign public IPv4 ✔
Go to:

Subnets → datacenter-pub-subnet

Click:
```bash
Actions → Edit subnet settings
```
Enable:
```bash
Auto-assign public IPv4 address
```
Save.

---

## 3. Create Internet Gateway

Go to:

VPC → Internet Gateways → Create

- Name: datacenter-igw  
Create
### Attach IGW to VPC
Select IGW → Click:
```bash
Actions → Attach to VPC
```
Choose:
```bash
datacenter-pub-vpc
```

- Attach to VPC: datacenter-pub-vpc  

---

## 4. Create Route Table
Go to:

VPC → Route Tables → Create

- Name: datacenter-rt  
Select VPC:
```bash
datacenter-pub-vpc
```
### Add Route to Internet
Open route table → Routes → Edit routes

- Add Route:
  - Destination: 0.0.0.0/0  
  - Target: Internet Gateway  
select
```bash
datacenter-igw
```
Save.

### Associate Subnet
Go to:
```bash
Subnet associations → Edit
```
Select
datacenter-pub-subnet
Save.

Associate with:
- datacenter-pub-subnet  

---

## 5. Create Security Group
Go to:
EC2 → Security Groups → Create

- Name: `datacenter-sg`  
- VPC: `datacenter-pub-vpc`
- Inbound Rule:
  - SSH (22) → 0.0.0.0/0  

Save.

---

## 6. Launch EC2 Instance
Go to:

EC2 → Launch Instance

- Name: datacenter-pub-ec2  
- AMI: Ubuntu  
- Instance Type: t3.micro  

### Network Settings

- VPC: datacenter-pub-vpc  
- Subnet: datacenter-pub-subnet  
- Auto Public IP: Enabled  
- Security Group: datacenter-sg  

---

# 🔍 Verification

✔ EC2 instance is running  
✔ Public IP assigned  
✔ SSH accessible  

---

# 🔑 SSH Command

```bash
ssh ubuntu@<PUBLIC-IP>
```

---

# 🌐 Architecture

Internet → Internet Gateway → Route Table (0.0.0.0/0) → Public Subnet (Auto IP enabled) → EC2 Instance

---

# 💡 Key Concepts

- Public subnet requires IGW + route + public IP  
- Security group controls access  
- EC2 must have public IP for internet access  

---

# ✅ Result

Public VPC successfully created and EC2 instance is accessible via SSH.

