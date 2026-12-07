# Apache Service Not Reachable on Port 8084 -- Incident Report

## Problem Statement

The monitoring system reported that the Apache HTTP service running on
**App Server 1 (stapp01)** was not reachable on port **8084**.

### Symptoms Observed

-   `curl http://stapp01:8084` from jump host failed.
-   Apache service failed to start with errors such as:

no listening sockets available, shutting down AH00015: Unable to open
logs

-   Port 8084 was not accessible externally.

### Possible Root Causes

1.  Apache service was not running.
2.  Port 8084 was already in use by another service (e.g., sendmail).
3.  Incorrect Apache configuration (wrong Listen port).
4.  Improper permissions on `/var/log/httpd`.
5.  Firewall or iptables blocking port 8084.

------------------------------------------------------------------------

# Investigation & Resolution Steps

## 1. Verify Apache Configuration

Check if Apache is configured to listen on port 8084:
```bash
sudo grep -i listen /etc/httpd/conf/httpd.conf
```
Ensure it contains:

Listen 8084

Validate configuration syntax:
```bash
sudo httpd -t
```
Expected output:

Syntax OK

------------------------------------------------------------------------

## 2. Check for Port Conflict

Verify if port 8084 is already in use:
```bash
sudo netstat -tulnp | grep 8084
```
If another service (like sendmail) is using the port:
```bash
sudo systemctl stop sendmail 
sudo systemctl disable sendmail
```
------------------------------------------------------------------------

## 3. Fix Log Directory Permissions

Check permissions:
```bash
ls -ld /var/log/httpd
```
If owned by root with restrictive permissions, fix it:
```bash
sudo chown -R apache:apache /var/log/httpd 
sudo chmod 755 /var/log/httpd
```
------------------------------------------------------------------------

## 4. Start and Enable Apache
```bash
sudo systemctl start httpd 
sudo systemctl enable httpd 
sudo systemctl status httpd
```
Verify Apache is listening:
```bash
sudo netstat -tulnp | grep 8084
```
Expected:

0.0.0.0:8084 LISTEN httpd

------------------------------------------------------------------------

## 5. Open Port 8084 in Firewall

If using iptables:
```bash
sudo iptables -I INPUT -p tcp --dport 8084 -j ACCEPT 
sudo iptables-save 
sudo tee /etc/sysconfig/iptables
```
If using firewalld:
```bash
sudo firewall-cmd --permanent --add-port=8084/tcp
sudo firewall-cmd --reload
```
------------------------------------------------------------------------

## 6. Validate from Jump Host

curl http://stapp01:8084

Successful response confirms:

-   Apache is running
-   Port 8084 is open
-   Service is reachable externally
-   No changes made to index.html

------------------------------------------------------------------------

# Final Status

The Apache service on stapp01 is now:

-   Running successfully
-   Listening on port 8084
-   Accessible from jump host
-   Securely configured without altering application files

Issue resolved successfully.
