
## Overview
The port scanner now supports different scanning modes, allowing flexibility based on user needs:

- **Quick Scan**: Scans a predefined list of common ports (e.g., 22, 80, 443, etc.).
- **Full Scan**: Scans all ports from 1 to 65535.
- **Custom Scan**: Allows users to define a specific port range for scanning.
- **Default Scan**: If no specific range is provided, the scanner defaults to scanning ports 1 to 1024.


---

## How It Works

### Quick Scan
By default, when using the `--quick` flag, the scanner will check only a predefined list of common ports, such as:

```
[22, 80, 443, 3389, 445, 8080, 8443, 53, 25, 110, 143, 587, 993, 995]
```

This significantly reduces scan time and is useful for quickly identifying commonly used open ports on a target.

### Full Scan
If you need a comprehensive scan of **all** possible ports (1-65535), you can use the `--full-scan` flag. This will override the default range and scan every port on the system, which may take a long time depending on the target.

If no flags are provided, the scanner defaults to scanning **ports 1-1024**, which are the well-known ports typically used by system services.

---
## Command Usage Examples

### Quick Scan (Common Ports Only)
```bash
python src/scanner.py scanme.nmap.org --quick
```

### Full Scan (All Ports 1-65535)
```bash
python src/scanner.py scanme.nmap.org --full
```

### Custom Scan (Specific Range, e.g., 20 to 100)
```bash
python src/scanner.py scanme.nmap.org 20 100
```

### Default Scan (Ports 1-1024)
```bash
python src/scanner.py scanme.nmap.org
```
```

This ensures users don't accidentally start a full scan without realizing the time implications.

---

## Why This Change?
- **Efficiency**: A full scan (1-65535) can take a long time. Having a quick scan option lets users get fast results on the most relevant ports.
- **Better Defaults**: Previously, not specifying a range would default to scanning **all** ports, which could be impractical.
- **User Control**: Now, users can choose between a fast overview (`--quick`), a normal scan (1-1024), or an exhaustive deep scan (`--full-scan`).

This improvement makes the tool more flexible while preventing unnecessary long scans by default.
