# Apache Port 3003 Security Fix (Datacenter)

## Problem

The security monitoring system detected that **Apache service running on port 3003** on the application servers was **open to all incoming traffic**.

Because **no firewall was configured**, the port was accessible from any host in the network.

This created a **security risk** because only the **Load Balancer (stlb01)** should communicate with the application servers.

### Infrastructure

| Server | IP | Role |
|------|------|------|
| stapp01 | 172.16.238.10 | App Server |
| stapp02 | 172.16.238.11 | App Server |
| stapp03 | 172.16.238.12 | App Server |
| stlb01 | 172.16.238.14 | Load Balancer |

### Issue

Apache Port **3003** was open for **everyone** instead of being restricted to the **Load Balancer**.

---

# Solution

The fix was implemented using **iptables firewall rules** on all application servers.

The firewall rules allow access to **port 3003 only from the Load Balancer (172.16.238.14)** and block all other traffic.

---

## Step 1 — Install iptables

```bash
sudo yum install -y iptables iptables-services
```

Enable firewall:

```bash
sudo systemctl enable iptables
sudo systemctl start iptables
```

---

## Step 2 — Allow Load Balancer Access

Allow traffic only from **stlb01**.

```bash
sudo iptables -I INPUT -p tcp -s 172.16.238.14 --dport 3003 -j ACCEPT
```

---

## Step 3 — Block All Other Access

```bash
sudo iptables -A INPUT -p tcp --dport 3003 -j DROP
```

This ensures only the **Load Balancer** can access Apache.

---

## Step 4 — Allow SSH Access

```bash
sudo iptables -I INPUT -p tcp --dport 22 -j ACCEPT
```
allow incoming packets that are part of an already established connection or related to one.
```bash
sudo iptables -A INPUT -m state --state ESTABLISHED,RELATED -j ACCEPT
```

---

## Step 5 — Save Firewall Rules

To ensure rules remain after reboot:

```bash
sudo service iptables save
```

or

```bash
sudo iptables-save > /etc/sysconfig/iptables
```
## step 6 - restart service
```bash
sudo systemctl restart iptables
```
---

# Verification

### Test from Load Balancer

```bash
curl http://stapp01:3003
```

Expected result:

Apache service reachable

### Test from Jump Host

```bash
curl http://stapp01:3003
```

Expected result:

Connection blocked

---

# Result

- iptables firewall installed
- Port **3003 restricted**
- Only **Load Balancer** can access Apache
- Firewall rules persist after reboot

---

If it still doesn’t work, remove the access rule that was added earlier and then add it again

```bash
sudo iptables -I INPUT 1 -p tcp -s 172.16.238.14 --dport 3003 -j ACCEPT

sudo iptables -I INPUT 2 -p tcp --dport 3003 -j DROP
```

# Author

Ganesh Khaire.