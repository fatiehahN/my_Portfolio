# Network Intrusion Detection and Security Monitoring Using Suricata IDS and Wazuh SIEM

- **Investigation Date:** 5 December 2026
- **Environment:** VMware Virtual Lab
- **Investigation Type:** Controlled Security Testing
- **Analyst Role:** SOC Analyst (Lab Simulation)

---

## 1. Executive Summary

This project was created to practise basic Security Operation Center (SOC) tasks. I used Suricata, Wazuh, Windows Firewall, and Microsoft Defender to monitor network activities and security events.

I performed several tests to check whether these tools could detect suspicious activities, record security events, and help with investigation. The main purpose was to understand how a SOC analyst monitors and investigates security alerts.

---

## 2. Lab Environment

| Component | Description |
| :--- | :--- |
| Virtualisation | VMware Workstation |
| Operating System | Ubuntu Server |
| Operating System | Windows 11 |
| SIEM | Wazuh 4.12.0 RC1 |
| IDS | Suricata 7.0.3 |
| Antivirus | Microsoft Defender |
| Ubuntu IP | `192.168.137.129` |
| Windows IP | `192.168.137.131` |

---

## 3. Project Implementation

### 3.1 Suricata IDS — Network Traffic Detection

**Objective:** To detect network traffic using Suricata.

**What I did:**
- Installed Suricata on Ubuntu Server and checked the service status:

  ```bash
  sudo systemctl restart suricata
  sudo systemctl status suricata
