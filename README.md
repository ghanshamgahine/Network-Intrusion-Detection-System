# 🛡️ Network Intrusion Detection System (NIDS) using Suricata on Kali Linux

![Platform](https://img.shields.io/badge/Platform-Kali%20Linux-blue)
![Tool](https://img.shields.io/badge/IDS-Suricata-red)
![Language](https://img.shields.io/badge/Scripting-Bash-green)
![Status](https://img.shields.io/badge/Project-Completed-success)

## 📌 Project Overview

This project demonstrates the implementation of a **Network Intrusion Detection System (NIDS)** using **Suricata** on Kali Linux.

The system continuously monitors network traffic, detects suspicious activities using custom detection rules, generates alerts in real-time, and implements a basic response mechanism using Linux Firewall (iptables).

---

## 🎯 Objectives

- Install and configure Suricata IDS
- Update Emerging Threats (ET) rules
- Create custom detection rules
- Detect network attacks in real time
- Monitor alerts using Suricata logs
- Simulate attacks using Nmap, Ping and SSH
- Block malicious IP addresses using iptables

---

## 🛠️ Technologies Used

- Kali Linux
- Suricata 8.0.5
- Nmap
- iptables
- Bash
- Nano Editor

---



## ⚙️ Installation

Update packages

```bash
sudo apt update
sudo apt upgrade -y
```

Install Suricata

```bash
sudo apt install suricata -y
```

Check Version

```bash
suricata --build-info
```

Update Rules

```bash
sudo suricata-update
```

Start Service

```bash
sudo systemctl start suricata
```

Check Status

```bash
sudo systemctl status suricata
```

---

## 📝 Custom Rules

The following custom rules were implemented.

```text
alert icmp any any -> any any (msg:"IDS ICMP PING DETECTED"; itype:8; sid 1000003; rev:1;)


```

---

## 🚀 Attack Simulation

The following activities were generated to test the IDS.

- ICMP Ping
- SSH Connection
- HTTP Request
- Nmap Scan
- Nmap Aggressive Scan

Example:

```bash
ping 192.168.157.129

nmap 192.168.157.129

sudo nmap -A 192.168.157.129
```

---

## 🚨 Alert Detection

Suricata successfully detected

- ICMP Ping
- SSH Connection
- HTTP Requests
- Nmap Scan
- DHCP Events

Alerts were monitored using

```bash
sudo tail -f /var/log/suricata/fast.log
```

---

## 🛡️ Response Mechanism

A basic response mechanism was implemented using Linux Firewall.

```bash
sudo iptables -A INPUT -s 192.168.157.129 -j DROP
```

Verify Rule

```bash
sudo iptables -L
```

---

## 📸 Screenshots

### 1. Suricata Installation (Version Information)
<img width="1717" height="916" alt="suricata install 1" src="https://github.com/user-attachments/assets/077f5ad4-d16f-43e1-a2a7-c8963ffd50be" />

---

### 2. Updating Emerging Threats Rules
<img width="1716" height="910" alt="update 2" src="https://github.com/user-attachments/assets/842dce3b-ede6-4e57-9965-a9c0c9c0a536" />


---

### 3. Custom IDS Rules Configuration
<img width="412" height="48" alt="file creation" src="https://github.com/user-attachments/assets/471ce741-3c1e-4d79-9ce4-b1d9903fdfc7" />
<img width="1711" height="907" alt="nano new" src="https://github.com/user-attachments/assets/060e28e3-30f9-49ae-9364-baa95bbcc412" />

---

### 4. Attack Simulation (Ping & Nmap Scan)
<img width="1715" height="911" alt="ping nmap" src="https://github.com/user-attachments/assets/3ee75775-ccb3-482a-8c87-5bbf902bc002" />

---

### 5. Real-Time Alert Detection
<img width="1722" height="907" alt="successfull" src="https://github.com/user-attachments/assets/8f4f6cc4-cb35-4053-ad3a-8e13bb5b6192" />


---

### 6. Response Mechanism (iptables)
<img width="1652" height="916" alt="response mechanism" src="https://github.com/user-attachments/assets/c0a9f73b-1efa-4ce9-aeed-34a115099d06" />


---
## ✅ Results

Successfully implemented a functional Network Intrusion Detection System capable of:

- Monitoring network traffic
- Detecting suspicious activities
- Generating alerts
- Detecting custom attack signatures
- Blocking attacker IP addresses

---

## 🔮 Future Improvements

- Integrate ELK Stack (Elasticsearch, Logstash, Kibana)
- Email alert notifications
- Automatic IP blocking using Suricata Eve JSON
- Web-based monitoring dashboard
- Integration with SIEM platforms

---

## 👨‍💻 Author

**Ghansham Gahine**

---

## 📜 License

This project is released under the MIT License.
