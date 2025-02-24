
### Feature Overview
This feature enhances the port scanner by identifying the services running on open ports. Instead of using a static dictionary mapping the services, we use Python’s built-in `socket.getservbyport(port, 'tcp')` to dynamically determine the service name for each scanned port.

### Implementation Details
- The function `socket.getservbyport(port, 'tcp')` retrieves the default service name associated with a given port.
- If no service is found, the scanner marks it as "Unknown."

### Code Snippet
```python
import socket

def get_service(port):
    """Returns the service name for a given port if available."""
    try:
        return socket.getservbyport(port, 'tcp')
    except OSError:
        return "Unknown"
```

### Example Output
Running the updated scanner on `scanme.nmap.org`:
```sh
$ python src/scanner.py scanme.nmap.org 20 80
Scanning scanme.nmap.org from port 20 to 80...
[OPEN] Port 22 (ssh) is open
[CLOSED] Port 23 (telnet) is closed
[CLOSED] Port 24 (Unknown) is closed
[CLOSED] Port 25 (smtp) is closed
```

### Benefits
✅ More accurate service detection

---
Next, parallel scanning to improve speed and add warnings for permission-restricted ports.
