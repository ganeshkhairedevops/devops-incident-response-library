# AWS VPC Peering: Public and Private VPC Connectivity

## 1. Objective

Configure VPC Peering between an AWS Default VPC (public VPC) and a
separate private VPC. The goal is to enable communication between an EC2
instance in the public VPC and an EC2 instance in the private VPC using
private IP addresses.

The setup is validated by connecting from an AWS client host to the
public EC2 instance over SSH, then pinging the private EC2 instance.

## 2. Generic Resource Naming

Use these generic resource names in this guide. Replace them with the
actual names used in your AWS environment.

  Resource                 Generic name / value
  ------------------------ --------------------------------
  Public VPC               `public-vpc` (AWS Default VPC)
  Public EC2 instance      `public-ec2`
  Private VPC              `private-vpc`
  Private VPC CIDR         `10.1.0.0/16`
  Private subnet           `private-subnet`
  Private subnet CIDR      `10.1.1.0/24`
  Private EC2 instance     `private-ec2`
  VPC Peering connection   `vpc-peering`

The Default VPC already exists in many AWS accounts. Identify it by the
**Default** indicator in **VPC → Your VPCs**. Record its actual CIDR.
Also record the actual public IPv4 address of `public-ec2` and private
IPv4 address of `private-ec2`; do not assume these values.

## 3. Architecture

``` text
AWS Client Host
      |
      | SSH (TCP 22) using /root/.ssh/id_rsa
      v
Public EC2: public-ec2
Public VPC: AWS Default VPC
      |
      | Route to 10.1.0.0/16
      |
      +----------- VPC Peering: vpc-peering -----------+
                                                        |
                                         Route to Default VPC CIDR
                                                        |
                                                        v
                                      Private VPC: private-vpc
                                      CIDR: 10.1.0.0/16
                                      Subnet: private-subnet
                                      CIDR: 10.1.1.0/24
                                      Private EC2: private-ec2
```

VPC peering does not automatically add routes or security-group
permissions. Those must be configured separately.

## 4. Create the VPC Peering Connection

1.  Open **AWS Console → VPC → Peering connections**.
2.  Choose **Create peering connection**.
3.  Enter:
    -   Name: `vpc-peering`
    -   Requester VPC: AWS Default VPC (`public-vpc` in this guide)
    -   Accepter VPC: `private-vpc`
4.  Choose **Create peering connection**.
5.  Select the new peering connection and choose **Actions → Accept
    request**.
6.  Confirm that the peering connection status is **Active**.

The two VPCs must have non-overlapping CIDR ranges and be in compatible
regions.

## 5. Configure the Public VPC Route Table

1.  Open **VPC → Your VPCs** and identify the VPC marked **Default**.
2.  Record its IPv4 CIDR. This is referred to as `<DEFAULT_VPC_CIDR>`
    below.
3.  Open **VPC → Subnets** and identify the subnet containing
    `public-ec2`.
4.  Open the route table associated with that subnet.
5.  Choose **Edit routes → Add route**.
6.  Add:

  Destination     Target
  --------------- ---------------
  `10.1.0.0/16`   `vpc-peering`

7.  Save the changes.

This route sends traffic destined for the private VPC through the
peering connection.

## 6. Configure the Private VPC Route Table

1.  Open **VPC → Subnets** and select `private-subnet`.
2.  Open its associated route table.
3.  Choose **Edit routes → Add route**.
4.  Add a route using the actual Default VPC CIDR recorded in Section 5:

  Destination            Target
  ---------------------- ---------------
  `<DEFAULT_VPC_CIDR>`   `vpc-peering`

5.  Save the changes.

Replace `<DEFAULT_VPC_CIDR>` with the actual CIDR shown in the AWS
Console. For example, use `172.31.0.0/16` only if that is the Default
VPC's real CIDR. Confirm that each route table is associated with the
intended subnet.

## 7. Configure Security Groups

### 7.1 Public EC2 security group

The security group attached to `public-ec2` must allow SSH from the AWS
client host:

  Type   Protocol     Port Source
  ------ ---------- ------ --------------------------------------------
  SSH    TCP            22 AWS client host's reachable source IP/CIDR

For a temporary lab diagnostic, `0.0.0.0/0` may be used if necessary,
but narrow or remove this rule afterward. Do not leave SSH open to the
entire internet in production.

### 7.2 Private EC2 security group

Add this inbound rule to the security group attached to `private-ec2`:

  Type              Protocol   Port   Source
  ----------------- ---------- ------ ----------------------
  All ICMP - IPv4   ICMP       All    `<DEFAULT_VPC_CIDR>`

Replace the placeholder with the actual Default VPC CIDR. This permits
ping from the public VPC. ICMP permission does not permit SSH or
application traffic; add only the additional ports required by your use
case.

## 8. Configure SSH Key Authentication to the Public EC2

The AWS client host contains the SSH key pair. Add its public key to the
`ec2-user` account on `public-ec2`.

### 8.1 Display the public key on the AWS client host

On the AWS client terminal, run:

``` bash
cat /root/.ssh/id_rsa.pub
```

Copy the complete public-key line. It typically begins with `ssh-rsa` or
`ssh-ed25519`.

**Security note:** Do not copy or share `/root/.ssh/id_rsa`; it is the
private key. If required, set its permissions on the AWS client host:

``` bash
chmod 600 /root/.ssh/id_rsa
```

### 8.2 Add the public key to the public EC2 instance

First obtain administrative access to `public-ec2` using a method
supported by your lab. Once logged in to the public EC2, run:

``` bash
sudo mkdir -p /home/ec2-user/.ssh
sudo chmod 700 /home/ec2-user/.ssh
```

Append the exact public-key line copied from the AWS client:

``` bash
echo "PASTE_THE_PUBLIC_KEY_LINE_HERE" | sudo tee -a /home/ec2-user/.ssh/authorized_keys
```

Set ownership and permissions:

``` bash
sudo chown -R ec2-user:ec2-user /home/ec2-user/.ssh
sudo chmod 600 /home/ec2-user/.ssh/authorized_keys
```

Appending preserves existing authorized keys. Do not overwrite the file.

### 8.3 Connect from the AWS client host

From the AWS client terminal, run:

``` bash
ssh -i /root/.ssh/id_rsa ec2-user@<PUBLIC_EC2_PUBLIC_IP>
```

Replace the placeholder with the actual public IPv4 address of
`public-ec2`.

If SSH times out, check inbound TCP port 22 on the public EC2 security
group, the public IPv4 address, the subnet's default route to an
Internet Gateway, network ACLs, and client network reachability. A
timeout usually indicates a network path issue rather than an SSH
key-authentication failure.

## 9. Test VPC Peering Connectivity

After logging in to `public-ec2`, find the private IPv4 address of
`private-ec2` in **EC2 → Instances**.

Run this command on `public-ec2`:

``` bash
ping -c 4 <PRIVATE_EC2_PRIVATE_IP>
```

Replace the placeholder with the actual private IPv4 address of
`private-ec2`.

Successful replies confirm ICMP connectivity between the VPCs over the
peering connection.

## 10. Troubleshooting

  ----------------------------------------------------------------------------
  Symptom                             Checks
  ----------------------------------- ----------------------------------------
  Peering is not active               Accept the peering request; verify both
                                      VPCs and regions.

  No route to peer VPC                Add the peer CIDR route to each relevant
                                      route table.

  Route exists but ping fails         Check the private EC2 security-group
                                      ICMP rule and network ACLs in both VPCs.

  SSH to public EC2 times out         Check inbound TCP 22, public IPv4,
                                      Internet Gateway route, network ACLs,
                                      and client reachability.

  SSH reports                         Verify the public key in
  `Permission denied (publickey)`     `/home/ec2-user/.ssh/authorized_keys`,
                                      its ownership, and permissions.

  Ping still fails                    Confirm the destination is the private
                                      EC2 private IP, routes are associated
                                      with the correct subnets, CIDRs do not
                                      overlap, and the instance/network
                                      firewall permits ICMP.
  ----------------------------------------------------------------------------

## 11. Completion Checklist

-   [ ] `vpc-peering` created and status is **Active**.
-   [ ] Public route table has `10.1.0.0/16` targeting the peering
    connection.
-   [ ] Private route table has `<DEFAULT_VPC_CIDR>` targeting the
    peering connection.
-   [ ] Private EC2 security group allows ICMP from the Default VPC
    CIDR.
-   [ ] Public EC2 allows SSH from the AWS client host as required.
-   [ ] AWS client public key is appended to the public EC2 `ec2-user`
    authorized keys.
-   [ ] SSH from the AWS client host to `public-ec2` succeeds.
-   [ ] Ping from `public-ec2` to `private-ec2` private IP succeeds.

## 12. Result

VPC Peering provides private network communication between the AWS
Default VPC and `private-vpc`. The task is validated when SSH from the
AWS client host to `public-ec2` succeeds and the public EC2 instance
receives ping replies from `private-ec2` using its private IP address.

Before reusing this guide, replace all placeholders with values from the
target AWS environment.
