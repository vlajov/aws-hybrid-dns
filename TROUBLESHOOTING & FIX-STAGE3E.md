# TROUBLESHOOTING & FIX - Stage 3E DNS Configuration

## Problem Overview

During Stage 3E of the AWS Hybrid DNS demo, you may encounter issues with the DNS configuration on the `A4L-ONPREM-APP` instance. The original instructions using `systemd-resolved` configuration may not work with current Amazon Linux AMI versions.

## What Went Wrong

The original approach attempted to configure DNS through `/etc/systemd/resolved.conf`, but this method is not effective on current EC2 instances. The systemd-resolved service configuration doesn't apply properly in the AWS environment.

## The Discovery Process

While building a home lab I installed FreeBSD on my old laptop. During setup process I learned that the custom DNS configuration is typically handled through `/etc/resolv.conf`. This fundamental Linux networking knowledge led to discovering the solution for this AWS demo.

## Working Solution: DHCP Client Configuration

I researched further, and actually the most reliable approach is to configure DNS through the DHCP client, which ensures persistence across reboots and network changes.

### Step-by-Step Fix

1. **Get DNS Server IPs**

   - Note down `A4L-ONPREM-DNSA` private IP
   - Note down `A4L-ONPREM-DNSB` private IP

2. **Connect to the App Server**

   - Select `A4L-ONPREM-APP` in EC2 Console
   - Right click → Connect → Session Manager → Connect

3. **Configure DHCP Client**

   ```bash
   sudo nano /etc/dhcp/dhclient.conf
   ```

4. **Add DNS Configuration**
   Add this line (replace with actual IPs):

   ```
   prepend domain-name-servers DNSA_PRIVATE_IP, DNSB_PRIVATE_IP;
   ```

5. **Save and Exit**

   - Press `Ctrl+O` to save
   - Press `Ctrl+X` to exit

6. **Restart Networking**

   ```bash
   sudo service network restart
   ```

7. **Verify Configuration**

   ```bash
   cat /etc/resolv.conf
   ```

   You should see both DNSA & DNSB servers' IP addresses listed.

8. **Test DNS Resolution**
   ```bash
   ping web.aws.animals4life.org
   ```

## Why This Works

- **DHCP Persistence**: The `prepend` directive adds the DNS servers before any DHCP-provided ones
- **Survives Reboots**: Configuration persists through instance restarts
- **Network Resilient**: Maintains settings during network service restarts

## Alternative Quick Fix

If you need immediate results, you can directly edit `/etc/resolv.conf`:

```bash
sudo nano /etc/resolv.conf
```

Add at the bottom:

```
nameserver DNSA_PRIVATE_IP
nameserver DNSB_PRIVATE_IP
```

- Press `Ctrl+O` to save
- Press `Ctrl+X` to exit

**Note**: This method works without restart but may be overwritten by DHCP on the next reboot.

- Both ways should result in DNS queries forwarded through the on-premises DNS servers to Route53 inbound endpoints.
