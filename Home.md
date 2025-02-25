# Port Scanner Wiki

## What Are Ports?
Ports are logical endpoints in a network connection that allow communication between devices. Each port is associated with a specific service, and they are identified by numbers ranging from 0 to 65535. Ports are divided into three categories:

- **Well-Known Ports (0-1023)**: Used by core services like HTTP (port 80), HTTPS (port 443), SSH (port 22), and FTP (port 21).
- **Registered Ports (1024-49151)**: Assigned to user applications and services.
- **Dynamic/Private Ports (49152-65535)**: Used for temporary connections.

## Why Scan Ports?
Port scanning is a technique used to identify open ports on a target system. This is useful for:

- **Security Auditing**: Detecting open and potentially vulnerable services.
- **Network Troubleshooting**: Identifying active services and checking for misconfigurations.
- **Penetration Testing**: Assessing security defenses and firewall rules.
- **Ethical Hacking**: Understanding attack surfaces before malicious actors do.

## Implementation Breakdown

### Basic Scanner (`src/scanner.py`)

This script scans a target IP within a specified port range.

```python
import socket
import argparse
from utils import print_status

def scan_port(ip, port):
    """Attempts to connect to a given port on a target IP."""
    try:
        with socket.socket(socket.AF_INET, socket.SOCK_STREAM) as s:
            s.settimeout(1)  # Timeout for connection attempt
            result = s.connect_ex((ip, port))  # Returns 0 if open
            if result == 0:
                print_status(f"[OPEN] Port {port} is open", "success")
            else:
                print_status(f"[CLOSED] Port {port} is closed", "warning")
    except Exception as e:
        print_status(f"Error scanning port {port}: {e}", "error")

def scan(target, start_port, end_port):
    """Scans ports in the specified range for a given IP."""
    print_status(f"Scanning {target} from port {start_port} to {end_port}...", "info")
    
    for port in range(start_port, end_port + 1):
        scan_port(target, port)

if __name__ == "__main__":
    parser = argparse.ArgumentParser(description="Simple Port Scanner")
    parser.add_argument("target", help="Target IP address to scan")
    parser.add_argument("start_port", type=int, help="Start of port range")
    parser.add_argument("end_port", type=int, help="End of port range")

    args = parser.parse_args()
    scan(args.target, args.start_port, args.end_port)
```

### Explanation 
- **`scan_port(ip, port)`**: 
  - Creates a socket.
  - Tries to connect to the specified port.
  - Uses `connect_ex()`, which returns `0` if the port is open.
  - Prints the result with `print_status()`.

- **`scan(target, start_port, end_port)`**:
  - Iterates over the given port range.
  - Calls `scan_port()` for each port.

- **Command-line Arguments**:
  - The script accepts a target IP and a port range.
  - Example usage: `python src/scanner.py scanme.nmap.org 20 100`

### Note :  
This was the initial version that works scanning ports sequentially, checking one port at a time. However, the latest version now **leverages parallel execution** using Python’s `ThreadPoolExecutor`, making it significantly faster. This allows multiple ports to be scanned simultaneously

🔎 **Learn more about parallel scanning [here](https://github.com/Santiago-Olivera/port-scanner/wiki/Parallel-Port-Scanning).**  

## Usage  
To scan a target, use:  
```bash
python src/scanner.py <target-ip> <start-port> <end-port>
```
Example : 

```bash
python src/scanner.py scanme.nmap.org 20 100
```

---
This documentation provides a foundational understanding of ports, why they are scanned, and an overview of the initial implementation. Further improvements will be added as the project progresses.

