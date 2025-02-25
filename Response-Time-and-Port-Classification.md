
## Overview
This update introduces **response time measurement** for scanned ports and enhances port classification based on observed response patterns. This helps in identifying ports that might be **filtered** or **blocked by a firewall**.

## How It Works
### 1. Measuring Response Time
Each port scan now records the **response time** in milliseconds. This is the time taken for a connection attempt to return a response, whether successful or not. The logic is as follows:

- If the connection is successful (port is open), the response time is recorded and displayed.
- If the connection is refused (port is closed), the response time is also recorded.

### 2. Detecting Possible Filtering or Firewall Blocking
In normal conditions, closed ports should return responses **fairly quickly** (within a few hundred milliseconds). However, if a port takes **over 1000ms** to respond, it may indicate **packet filtering**, such as by a firewall or intrusion prevention system.

### 3. Classification Based on Response Time
Ports are now classified into three categories:

| Status        | Condition | Meaning |
|--------------|-----------|----------|
| **Open** (`[OPEN]`) | Connection successful | The port is open and responding. |
| **Closed** (`[CLOSED]`) | Connection refused in normal time | The port is closed but reachable. |
| **Possibly Filtered** (`[FILTERED?]`) | Response time > 1000ms | The port may be filtered by a firewall or security system. |

## Example Output
```
[OPEN] Port 22 (ssh) is open - Response Time: 223.98ms
[OPEN] Port 80 (http) is open - Response Time: 128.95ms

[WARNING] All closed ports have response times >1000ms. This may indicate a firewall or filtering.
[FILTERED?] Port 443 (https) is possibly filtered - Response Time: 1504.22ms
[CLOSED] Port 8080 (http-alt) is closed - Response Time: 134.78ms
```

## Why High Response Times Indicate Filtering
Firewalls and security mechanisms often **delay or drop packets** instead of outright rejecting them. This behavior makes scanning harder because:

1. **Firewalls use time-based rules** – Instead of responding with a rejection, they let the connection attempt "hang" before timing out.
2. **Some IDS/IPS systems throttle responses** – They introduce artificial delays to discourage automated scans.
3. **Unreachable ports on filtered networks** – If an entire network range is protected, closed ports won’t immediately refuse connections.

By monitoring response times, the scanner can infer if security measures are in place, even without direct confirmation from the target system.

