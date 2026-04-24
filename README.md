# Wazuh-Pihole-Deployment
A comprehensive Home SOC &amp; Network Hardening project utilizing Raspberry Pi 5, Wazuh SIEM, and Pi-hole v6 to monitor, block, and analyze network threats in real-time.
Project Aidan-Shield: Enterprise-Grade SOC & IPAM Deployment
📖 Project Overview
Project Aidan-Shield is a dedicated Security Operations Center (SOC) built on a Raspberry Pi 5 infrastructure. This project simulates a corporate security environment by centralizing IP Address Management (IPAM), implementing Network-wide Perimeter Defense, and deploying Host-based Intrusion Detection Systems (HIDS) across a distributed network of Windows and Linux endpoints.
The objective was to transition from unmanaged consumer network hardware to a hardened, transparent architecture capable of real-time threat detection and forensic attribution.
🛠️ Technical Arsenal
• Compute: Raspberry Pi 5 (8GB) | ARM64 Architecture
• SIEM/HIDS: Wazuh Manager & Indexer
• Perimeter Defense/IPAM: Pi-hole v6 (FDP Protocol)
• Secure Remote Access: WireGuard VPN (Site-to-Site Simulation)
• Infrastructure: Raspberry Pi OS Bookworm (Hardened)
🚀 Engineering Phases
I. Hardened OS Provisioning & Headless Deployment
• Initialization: Flashed Raspberry Pi OS (64-bit) with pre-configured SSH keys and disabled default credentials to ensure a "Secure-by-Design" first boot.
• Remote Management: Established a secure headless management terminal via SSH, minimizing physical attack vectors.
II. IPAM Migration (The DHCP Authoritative Shift)
A critical requirement for security monitoring is attribution. I migrated DHCP authority from a Netgear Nighthawk (Consumer Router) to a centralized Pi-hole v6 instance.
• Service Decoupling: Disabled the router's unmanaged DHCP server to prevent IP conflicts and "Shadow IT" devices from joining the network unmonitored.
• Static Infrastructure: Implemented OS-level static IP configuration to ensure the "North Star" security node remains reachable during network instability.
III. SIEM Deployment & Endpoint Telemetry
• Wazuh Manager: Orchestrated the installation of the Wazuh central engine on the Pi 5 to act as the log aggregator and alert generator.
• Endpoint Hardening: Deployed Wazuh agents to high-value targets, including a primary gaming workstation and a remote laptop.
• Capabilities: Enabled File Integrity Monitoring (FIM) and automated rootkit detection to provide real-time alerts on system-level changes.
⚔️ Technical Challenges & Remediation (Case Studies)
Case 1: Resolving Service Contention in Linux Bookworm
The Issue: The security node exhibited "Interface Aliasing," where it held multiple IP addresses simultaneously. This was identified as a conflict between the legacy dhcpcd service and the modern NetworkManager stack.
The Remediation: Utilized systemctl to mask the legacy service, ensuring it could not be re-activated by dependent processes. I then enforced a strictly manual IP policy via nmtui to stabilize the identity of the SOC node.

sudo systemctl stop dhcpcd
sudo systemctl disable dhcpcd
sudo systemctl mask dhcpcd

Case 2: Achieving DNS Transparency for Forensics
The Issue: Initial logs showed 100% of traffic originating from the Gateway (192.168.1.1). This "Proxy Effect" prevented individual client attribution.
The Remediation: Re-architected the network flow by implementing Conditional Forwarding. This forced the SOC to resolve local hostnames directly, providing granular visibility into which specific device triggered a security event.
📈 Security Posture & Visibility
• Attack Surface Reduction: Neutralized potential malvertising and telemetry trackers at the DNS level.
• Continuous Monitoring: Established a real-time heartbeat with all monitored endpoints.
• Audit Trail: Generated a 100% transparent query log for all outbound network requests.
💡 Lessons Learned
• Legacy Service Risk: Discovered how un-decommissioned legacy services can undermine new security policies.
• Network Visibility as a Foundation: Confirmed that SIEM alerts are only as good as the attribution data (IP/Hostname) behind them.
Author: Aidan Smith | Cybersecurity Student @ WCC
Mission Status: 🟢 Active Monitoring | Focus: Incident Response & Network Hardening
