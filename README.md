# Azure-VM-Remote-Access-Network-Security-Configuration2
Azure VM Remote Access &amp; Network Security Configuration2


Azure VM Remote Access & Network Security Configuration

Project Overview

This project demonstrates the configuration of secure remote access to an Azure Virtual Machine (VM) using Network Security Groups (NSGs). It includes both Windows (RDP) and Linux (SSH) connectivity, along with verification of system access and applied security controls.

The goal is to simulate a real-world cloud environment where multiple access methods are controlled and secured.

⸻

Architecture Summary

Components Used:

* Azure Virtual Machine (Linux-based with GUI enabled)
* Virtual Network (VNet)
* Subnet (default)
* Network Interface (NIC)
* Network Security Group (NSG)
* Public IP Address

Flow:

Client Machine → Internet → NSG Rules → VM (via Public IP)

⸻

1. Network Security Group (NSG) Configuration

An NSG was attached to the VM’s network interface to control inbound and outbound traffic.

Inbound Security Rules

Priority	Name	Port	Protocol	Source IP	Action
300	SSH	22	TCP	Any	Allow
320	HTTP	80	TCP	Any	Allow
340	RDP	3389	TCP	102.88.110.209	Allow

Default Rules (Azure Managed)

* AllowVnetInBound
* AllowAzureLoadBalancerInBound
* DenyAllInBound

Key Observations

* RDP access is restricted to a specific IP, improving security
* SSH is open to all sources (functional but not fully secure)
* Deny-all rule ensures least privilege for unspecified traffic

⸻

2. Public IP Address Identification

The VM was assigned the following public IP:

20.245.102.60

This IP enables external connectivity via:

* SSH (Port 22)
* RDP (Port 3389)

⸻

3. Remote Access Configuration

3.1 Windows Remote Desktop (RDP)

Protocol: RDP
Port: 3389
Authentication: Username & Password

Steps:

1. Launch Remote Desktop Client
2. Enter public IP address
3. Provide admin credentials
4. Establish connection

Result:
Successful connection to the VM desktop environment.

⸻

3.2 Linux Secure Shell (SSH)

Protocol: SSH
Port: 22
Authentication: Password-based

Command:

ssh asiwaju-vm1@20.245.102.60

Result:
Successful terminal access to the VM.

⸻

4. System Access Verification

After establishing connections, system access was verified through:

GUI Interaction:

* Accessed XFCE desktop environment
* Navigated file system using file manager (Thunar)
* Explored:

/home/asiwaju-vm1/Desktop

CLI Interaction:

* Executed package updates
* Observed system processes
* Verified system status messages:
    * Kernel up-to-date
    * No services required restart

Outcome:
Confirmed full administrative access and system usability.

⸻

5. Security Implementation & Analysis

Implemented Controls:

* Restricted RDP access to a single trusted IP
* Maintained default deny-all inbound rule
* Segregated access via protocol-specific ports

Security Gaps Identified:

* SSH allows access from any IP (0.0.0.0/0)
* Password-based authentication used (less secure than keys)

⸻

6. Recommended Security Enhancements

To align with industry best practices:

Network-Level Improvements:

* Restrict SSH to specific IP:

Source: <your-public-ip>

* Remove HTTP rule if not required

Authentication Improvements:

* Use SSH key-based authentication
* Disable password authentication:

PasswordAuthentication no

Monitoring & Access Control:

* Enable Azure Defender for Cloud
* Enable NSG flow logs
* Use Just-In-Time (JIT) VM access

⸻

7. Remote Session Management

Proper session handling was demonstrated:

* No idle sessions left running
* System confirmed:
    * No services pending restart
    * No active outdated sessions
* Sessions terminated after use

⸻

8. Evidence (Screenshots)

The repository includes proof of:

* NSG configuration and rules
* Public IP assignment
* SSH terminal connection
* RDP/GUI desktop session
* File system navigation

⸻

9. Challenges & Troubleshooting

Issue	Resolution
Unable to connect via RDP	Verified NSG rule and correct source IP
SSH access issues	Confirmed port 22 open and credentials correct
GUI not loading	Installed XFCE desktop and configured XRDP

⸻

10. Conclusion

This project successfully demonstrates:

* Configuration of NSGs for controlled access
* Dual remote connectivity (RDP & SSH)
* Verification of VM usability via GUI and CLI
* Application of basic cloud security principles

The environment reflects a realistic cloud deployment scenario, with clear opportunities for further hardening using industry best practices.

⸻

11. Future Improvements

* Implement Bastion host instead of exposing RDP/SSH publicly
* Automate deployment using ARM/Bicep templates
* Integrate RBAC for role-based access control
* Enable logging and alerting for security monitoring
