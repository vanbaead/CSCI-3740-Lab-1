

# CSCY/CSCI 3740 – Computer Security
## Lab 1: Network Configuration and Firewall Protection

---

## Student Information

**Name:** Adam Vanbaelinghem  
**Email:** adam.vanbaelinghem@ucdenver.edu

**Contribution (Person 2 – Firewall Core):**  
Responsible for firewall configuration and testing using iptables. Implemented firewall rules for HTTP blocking, Apache access control, restoring HTTP access, default DROP policy, packet logging, loopback interface rules, ICMP rules, and stateful firewall configuration. Produced firewall.sh script and validation screenshots.

---

# 1. Environment Setup

Two Ubuntu virtual machines were created for this lab:

- **Client A**
- **Server A**

Both VMs were connected using a VirtualBox internal network so they could communicate directly while remaining isolated from the host machine.

Connectivity between the machines was verified using `ping`.

![Internal Network Ping](Screenshots/T4_internal_network_ping.png)

---

# 2. Task 1 – Network Interfaces

Command used:

```
sudo ip link
```

The `ip link` command displays network interfaces detected by the Linux kernel. Each interface includes its name, MAC address, and link state.

Modern Linux distributions use predictable interface names such as `enp0s1` instead of older names like `eth0`.

![ip link output](Screenshots/T1_ip_link_interfaces.png)

---

# 3. Task 2 – Network Interface IP Addresses

Command used:

```
sudo ip address
```

or

```
sudo ip -4 address
```

This command shows the IP addresses assigned to each network interface. It allows us to identify which interface is connected to the internal network and which is connected to NAT.

![ip address output](Screenshots/T2_ip_address_output.png)

---

# 4. Task 3 – IP Address, Netmask, and Subnet

Example values observed:

```
IP Address: 192.168.10.10
Subnet Mask: 255.255.255.0
```

Network address calculation:

```
Network Address = IP AND Netmask

192.168.10.10
255.255.255.0
--------------
192.168.10.0
```

This means both machines belong to the subnet:

```
192.168.10.0/24
```

Systems within the same subnet can communicate directly without routing.

![Subnet identification](Screenshots/T3_subnet_identification.png)

---

# 5. Task 4 – Internal Network Discussion

Client A and Server A were configured on a **VirtualBox Internal Network**. This network type allows communication between virtual machines that share the same internal network name.

However, the host machine cannot communicate with these VMs because the internal network does not expose any interface to the host system.

This configuration provides isolation, which is useful for security testing and controlled lab environments.

![VM connectivity ping](Screenshots/T4_internal_network_ping.png)

---

# 6. Task 5 – Host Routing Table

Command executed on the host machine:

```
netstat -rn
```

The routing table shows the network routes used by the host operating system. The default gateway entry identifies which interface is responsible for sending traffic to external networks.

![Host routing table](Screenshots/T5_host_routing_table.png)

---

# 7. Task 6 – Guest Routing Table

Command executed on the VM:

```
ip -4 route
```

The routing table inside the guest OS identifies which interface is used to reach the default gateway and external networks.

![Guest routing table](Screenshots/T6_guest_routing_table.png)

---

# 8. Task 7 – Installing and Testing SSH

Commands executed on Server A:

```
sudo apt update
sudo apt install openssh-server -y
```

Check SSH service status:

```
sudo systemctl status ssh
```

The output confirmed that the SSH service was active and running.

![SSH service running](Screenshots/T7_ssh_service_running.png)

---

# 9. Task 8 – SSH Connection Test

Command executed on Client A:

```
ssh username@192.168.10.1
```

After entering the password, the SSH connection successfully opened a remote terminal session on Server A.

![Successful SSH connection](Screenshots/T7_ssh_connection_success.png)

---

# 10. Apache Web Server Installation

Commands executed on Server A:

```
sudo apt install apache2 -y
sudo systemctl start apache2
```

Test locally:

```
curl http://localhost
```

![Apache local test](Screenshots/T9_apache_local_test.png)

---

# 11. Apache Remote Access Test

Command executed on Client A:

```
curl http://server_ip
```

![Apache remote test](Screenshots/T9_apache_remote_test.png)

---

# 12. Inspecting Default Firewall Rules

Commands executed:

```
sudo iptables -t filter -L -v
sudo iptables -t nat -L -v
sudo iptables -t mangle -L -v
```

These commands display firewall rules currently configured on the system.

![Default iptables rules](Screenshots/FW0_default_iptables_rules.png)

---

# 13. Firewall Task 1 – Block HTTP Browsing

Rule used:

```
iptables -A OUTPUT -p tcp --dport 80 -j DROP
```

This rule blocks HTTP traffic while still allowing HTTPS.

![HTTP blocked HTTPS working](Screenshots/FW1_http_block_https_working.png)

---

# 14. Firewall Task 2 – Block Apache HTTP Access

Rule used:

```
iptables -A INPUT -p tcp --dport 80 -j DROP
```

This prevents external HTTP access to the Apache server.

![Apache HTTP blocked](Screenshots/FW2_apache_http_blocked.png)

---

# 15. Firewall Task 3 – Restore HTTP Browsing

Rule removed:

```
iptables -D OUTPUT 1
```

This restores normal HTTP browsing.

![HTTP restored](Screenshots/FW3_http_restored.png)

---

# 16. Firewall Task 4 – Default DROP Policy

Commands executed:

```
iptables -P INPUT DROP
iptables -P OUTPUT DROP
iptables -P FORWARD DROP
```

![Default DROP policy effect](Screenshots/FW4_default_drop_effect.png)

---

# 16.1 Firewall Logging – Dropped Packets

To debug firewall behavior, packet logging was enabled.

Example logging rules:

```
iptables -N input_log
iptables -N output_log

iptables -A input_log -j LOG --log-prefix "INPUT DROP: "
iptables -A output_log -j LOG --log-prefix "OUTPUT DROP: "

iptables -A INPUT -j input_log
iptables -A OUTPUT -j output_log
```

Logs were monitored using:

```
sudo tail -f /var/log/kern.log
```

![Dropped packet logs](Screenshots/FW5_logging_kernlog.png)

![Ping blocked by firewall](Screenshots/FW5_ping_blocked.png)

---

# 17. Firewall Task 6 – Enable Loopback Traffic

Rules added:

```
iptables -A INPUT -i lo -j ACCEPT
iptables -A OUTPUT -o lo -j ACCEPT
```

![Loopback enabled](Screenshots/FW6_loopback_enabled.png)

---

# 18. Firewall Task 7 – Allow Outbound ICMP

Rules added:

```
iptables -A OUTPUT -p icmp --icmp-type echo-request -j ACCEPT
iptables -A INPUT -p icmp --icmp-type echo-reply -j ACCEPT
```

![ICMP outbound allowed](Screenshots/FW7_icmp_outbound_allowed.png)

---

# 19. Firewall Task 8 – Stateful Firewall Rules

Rules added:

```
iptables -A OUTPUT -p tcp -m conntrack --ctstate NEW,ESTABLISHED -j ACCEPT
iptables -A INPUT -p tcp -m conntrack --ctstate ESTABLISHED,RELATED -j ACCEPT
```

These rules allow outbound connections while permitting return traffic from established sessions.

![Stateful firewall browsing](Screenshots/FW8_stateful_firewall_browsing.png)

---

# 20. firewall.sh Script

```
#!/bin/bash

iptables -F

iptables -P INPUT DROP
iptables -P OUTPUT DROP
iptables -P FORWARD DROP

iptables -A INPUT -i lo -j ACCEPT
iptables -A OUTPUT -o lo -j ACCEPT

iptables -A OUTPUT -p icmp --icmp-type echo-request -j ACCEPT
iptables -A INPUT -p icmp --icmp-type echo-reply -j ACCEPT

iptables -A OUTPUT -p tcp -m conntrack --ctstate NEW,ESTABLISHED -j ACCEPT
iptables -A INPUT -p tcp -m conntrack --ctstate ESTABLISHED,RELATED -j ACCEPT
```

---

# 21. Conclusion

This lab demonstrated the use of Linux networking tools and firewall configuration techniques. Through configuring iptables rules, we were able to control network traffic, enforce security policies, and analyze blocked packets through logging. The lab also illustrated how virtualization can be used to safely simulate real-world network environments.