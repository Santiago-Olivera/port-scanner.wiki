# Port Scanner Wiki

## 🔍 What Are Ports?
Ports are **logical endpoints** in a network that allow devices to communicate. They are numbered from **0 to 65535** and divided into three categories:

- **Well-Known Ports (0-1023)**: Used by system processes (e.g., HTTP - 80, HTTPS - 443, SSH - 22, FTP - 21).
- **Registered Ports (1024-49151)**: Assigned to specific applications and services.
- **Dynamic/Private Ports (49152-65535)**: Used for temporary or private connections.

## 🚀 Why Scan Ports?
Port scanning helps identify **open ports** on a system, which is essential for:

- 🔐 **Security Auditing** – Detecting open and potentially vulnerable services.
- 🛠 **Network Troubleshooting** – Identifying active services and misconfigurations.
- 🏴‍☠️ **Penetration Testing & Ethical Hacking** – Assessing attack surfaces and firewall rules.

## 📌 About This Project
This project is a **fast, efficient, and flexible port scanner** written in Python. It allows users to:

✅ Scan **specific ports, full ranges, or common ports**
✅ Detect **running services** on open ports
✅ Use **parallel scanning** for faster results
✅ Measure **response time** to identify possible filtering
✅ **Export results** to JSON or CSV
✅ Handle **timeouts and exceptions** gracefully

🔗 **For a detailed breakdown, check the [README](https://github.com/Santiago-Olivera/port-scanner/blob/main/README.md)**.

## 🔧 How It Works
The scanner supports multiple modes:

- **Quick Scan** – Scans only well-known ports
- **Full Scan** – Scans the entire range (1-65535)
- **Custom Scan** – Scans a user-defined range
- **Default Scan** – Uses a standard list of ports

Parallel execution is enabled using Python’s `ThreadPoolExecutor`, making the scan much faster than sequential methods.

📖 Learn more about each mode in the **[Scanning Modes Wiki](https://github.com/Santiago-Olivera/port-scanner/wiki/Quick-Scan-,-Full-Scan,-Custom-Scan,-Default-Scan)**.

## 📤 Exporting Results
Results can be saved as **JSON** or **CSV** for further analysis:
```bash
python src/scanner.py scanme.nmap.org 20 100 --json results.json
python src/scanner.py scanme.nmap.org 20 100 --csv results.csv
```
📖 Learn more about exporting in the **[Exporting Results Wiki](https://github.com/Santiago-Olivera/port-scanner/wiki/Quick-Scan-,-Full-Scan,-Custom-Scan,-Default-Scan#exporting-results)**.

## 🏎 Parallel Scanning
To **speed up the scanning process**, the tool uses multi-threading.

🔗 Read about it in **[Parallel Port Scanning](https://github.com/Santiago-Olivera/port-scanner/wiki/Parallel-Port-Scanning)**.

## ⏳ Response Time & Port Classification
By measuring **response times**, the scanner can detect:
- Open ports
- Closed ports
- Ports possibly filtered by firewalls

🔗 Details: **[Response Time and Port Classification](https://github.com/Santiago-Olivera/port-scanner/wiki/Response-Time-and-Port-Classification)**.

## 🛠 Running Services Detection
The scanner identifies **which services** are running on open ports using Python’s built-in `socket` module.

🔗 More information: **[Running Services Detection](https://github.com/Santiago-Olivera/port-scanner/wiki/Running-Services-Detection)**.

## 🔗 Further Reading
- [What Are Ports?](https://github.com/Santiago-Olivera/port-scanner/wiki/What-Are-Ports)
- [How Port Scanners Work](https://github.com/Santiago-Olivera/port-scanner/wiki/How-Port-Scanners-Work)
- [Project Roadmap](https://github.com/Santiago-Olivera/port-scanner/wiki/Project-Roadmap)

This documentation will continue evolving with new features and improvements! 🚀
