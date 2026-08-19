# Task 3 - Penetration Testing Toolkit

A modular Python toolkit with port scanner, banner grabber, and brute-forcer modules.

## ⚠️ Legal Warning
**Only test on systems you own or have explicit written permission to test!**
- Use with local VMs: Metasploitable, your own test servers
- Unauthorized access is illegal

## Features
- **Port Scanner**: Multi-threaded TCP port scanner
- **Banner Grabber**: Service identification on open ports
- **Brute Forcer**: Credential testing framework (demo/template)

## Requirements
- Python 3.9+
- Standard library only (`socket`, `threading`, `argparse`, `concurrent.futures`)

## Installation
```bash
cd Task3_PentestToolkit
# No external dependencies required
```

## Usage

### Port Scanner
```bash
# Scan common ports (1-1000)
python pentest_toolkit.py scan 192.168.1.100

# Scan specific ports
python pentest_toolkit.py scan 192.168.1.100 -p 22,80,443,8080

# Scan port range
python pentest_toolkit.py scan 192.168.1.100 -p 1-65535

# Custom timeout and threads
python pentest_toolkit.py scan 192.168.1.100 -t 2.0 -T 200
```

### Banner Grabber
```bash
# Grab banners from specific ports
python pentest_toolkit.py banner 192.168.1.100 -p 22,80,443

# With custom timeout
python pentest_toolkit.py banner 192.168.1.100 -p 1-1000 -t 5.0
```

### Brute Forcer (Demo/Template)
```bash
# Using default wordlists
python pentest_toolkit.py brute 192.168.1.100 -p 80

# With custom wordlists
python pentest_toolkit.py brute 192.168.1.100 -p 22 -u users.txt -P passwords.txt
```

## Example Output

### Port Scan
```
[PortScanner] Scanning 192.168.1.100 on 1000 ports...
[PortScanner] Scan completed in 3.45s. Found 4 open ports.

Open ports on 192.168.1.100:
  22/tcp - ssh
  80/tcp - http
  443/tcp - https
  3306/tcp - mysql
```

### Banner Grab
```
[BannerGrabber] Grabbing banners for 4 ports...
  Port 22: SSH-2.0-OpenSSH_8.2p1 Ubuntu-4ubuntu0.5
  Port 80: Apache/2.4.41 (Ubuntu)
  Port 443: Apache/2.4.41 (Ubuntu)
  Port 3306: 5.7.33-0ubuntu0.18.04.1
```

## Test Targets
- **Metasploitable 2/3**: Vulnerable Linux VM for practice
- **DVWA**: Damn Vulnerable Web App
- **Local VMs**: Your own VirtualBox/VMware instances

## Module Details

### Port Scanner
- Multi-threaded using `ThreadPoolExecutor`
- Configurable timeout and thread count
- Supports port ranges (1-1000) and lists (22,80,443)
- Shows service names for known ports

### Banner Grabber
- Connects to open ports and sends probes
- Supports HTTP, SSH, and generic services
- Configurable timeout
- Returns truncated banners (200 chars)

### Brute Forcer
- **Template/Demo only** - implements HTTP Basic Auth example
- Extend for SSH, FTP, RDP, SMB, etc.
- Supports username/password wordlists
- Thread-safe attempt counter

## Extending the Brute Forcer
To add real protocol support, implement `test_credentials()` for each protocol:

```python
# SSH example (requires paramiko)
def test_ssh(self, username, password):
    import paramiko
    client = paramiko.SSHClient()
    client.set_missing_host_key_policy(paramiko.AutoAddPolicy())
    try:
        client.connect(self.target, self.port, username, password, timeout=self.timeout)
        return True
    except:
        return False

# FTP example
def test_ftp(self, username, password):
    import ftplib
    try:
        ftp = ftplib.FTP()
        ftp.connect(self.target, self.port, timeout=self.timeout)
        ftp.login(username, password)
        return True
    except:
        return False
```

## Wordlists
Create wordlist files (one entry per line):
```
# users.txt
admin
root
administrator
user
test

# passwords.txt
password
123456
admin
root
password123
```

## Ethical Use
- Only test authorized systems
- Use rate limiting (delay parameter)
- Log all activities
- Report findings to system owners
- Follow responsible disclosure