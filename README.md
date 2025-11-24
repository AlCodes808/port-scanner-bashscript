# Network Port Scanner: Bash Scripting for Reconnaissance

## Summary

Developed two Bash-based port scanning utilities utilizing Netcat to perform network reconnaissance and identify open ports on target systems. This project demonstrates practical application of scripting for security assessments, network enumeration, and automated vulnerability discovery.

**Target Environment**: Ubuntu Linux 22.04  
**Tools Used**: Bash, Netcat (nc), grep, file I/O redirection  
**Attack Vector**: TCP connection enumeration  

---

## Objective

Build automated port scanning capabilities to identify:
- Active network services
- Open TCP ports on target hosts
- Potential attack surfaces
- Service availability for further enumeration

---

## Lab Environment

**Attacker Machine**: Ubuntu Desktop (172.31.24.30)  
**Target Machine**: Linux Server (172.31.24.10)  
**Network**: Internal subnet 172.31.24.0/24

---

## Phase 1: Basic Port Scanner Development

### Reconnaissance

Initial connectivity test to verify network access to target:

```bash
nc -vz 172.31.24.10 22
```

**Result**: Connection to port 22 succeeded - SSH service detected and accessible.

### Tool Development

Created `port_scanner.sh` with dynamic input capabilities:

```bash
#!/bin/bash
echo "\n"
echo "Please enter the IP address to be scanned: "
read ip_add
echo "Please enter the port to be scanned: "
read port
echo "The results of the scan are..."
nc -vz $ip_add $port
```

**Key Features**:
- User-defined target IP addressing
- Custom port specification
- Real-time connection feedback
- Verbose output for analysis

### Execution & Results

```bash
sh port_scanner.sh
# Input: 172.31.24.10
# Input: 22
# Output: Connection to 172.31.24.10 22 port [tcp/ssh] succeeded!
```

**Finding**: SSH service (port 22) confirmed open on target system.

---

## Phase 2: Advanced Multi-Port Scanner

### Enhanced Capabilities

Developed `new_scanner.sh` to address limitations of single-port scanning:

**Improvements**:
- Multi-port scanning from external configuration
- Result logging to persistent storage
- Automated filtering of successful connections
- Scalable port list management

### Port Configuration

Created `ports.txt` containing common service ports:

```
21 22 23 25 53 80 110 111 135 139 143 443 445 993 995 1723 3306 3389 5900 8080
```

**Ports targeted**:
- FTP (21), SSH (22), Telnet (23)
- SMTP (25), DNS (53), HTTP (80)
- POP3 (110), HTTPS (443), SMB (445)
- MySQL (3306), RDP (3389), VNC (5900)
- HTTP-Alt (8080)

### Script Architecture

```bash
#!/bin/bash
echo "Please enter the IP address to be scanned: "
read ip_add
port_range=$(cat ./ports.txt)
echo "\n"
nc -vz $ip_add $port_range > scan_$ip_add.txt 2>&1
echo "Scanning completed, the following ports are open on the target $ip_add: "
echo "\n"
cat scan_$ip_add.txt | grep "succeeded"
echo "\n"
```

**Technical Implementation**:
- Variable substitution for dynamic targeting
- File-based port configuration for flexibility
- Output redirection (`>`) and error handling (`2>&1`)
- Grep filtering for successful connections only
- Results stored in `scan_[IP].txt` format

### Execution & Findings

```bash
sh new_scanner.sh
# Input: 172.31.24.10
```

**Terminal Output** (filtered results):
```
Connection to 172.31.24.10 22 port [tcp/ssh] succeeded!
Connection to 172.31.24.10 80 port [tcp/http] succeeded!
Connection to 172.31.24.10 443 port [tcp/https] succeeded!
```

**Full Results** (from `scan_172.31.24.10.txt`):
- All connection attempts logged
- Failed connections documented
- Timestamped for audit trail

---

## Findings & Analysis

### Open Ports Discovered

| Port | Service | Status | Security Implication |
|------|---------|--------|---------------------|
| 22   | SSH     | Open   | Remote access available - verify authentication strength |
| 80   | HTTP    | Open   | Web server active - potential web vulnerabilities |
| 443  | HTTPS   | Open   | Encrypted web traffic - check certificate validity |

### Attack Surface Assessment

**Exposed Services**: 3 critical services identified  
**Risk Level**: Medium - standard web/SSH configuration  

**Recommendations**:
1. Verify SSH key-based authentication is enforced
2. Enumerate web applications on ports 80/443 for vulnerabilities
3. Scan for outdated service versions
4. Implement firewall rules to restrict access

---

## Technical Analysis

### Netcat Flags Explained

```bash
nc -vz $ip_add $port_range
```

- `-v` (verbose): Provides detailed connection status
- `-z` (zero I/O): Scan mode without sending data (stealthier)

### Output Redirection

```bash
> scan_$ip_add.txt 2>&1
```

- `>`: Redirects stdout to file
- `2>&1`: Redirects stderr to same destination as stdout
- Result: Complete logging of all output

### Grep Filtering

```bash
grep "succeeded"
```

- Extracts only successful connections from full scan log
- Enables quick identification of open ports
- Reduces noise from failed connection attempts

---

## Operational Security Considerations

**Detectability**: 
- TCP connection-based scanning generates logs on target
- Firewall/IDS may detect sequential connection attempts
- Not a stealth reconnaissance technique

**Legal Compliance**:
- All scanning performed on authorized lab infrastructure
---

## Skills Demonstrated

✅ Bash scripting and automation  
✅ Network reconnaissance techniques  
✅ TCP/IP protocol understanding  
✅ Linux command-line proficiency  
✅ Security tool development  
✅ Log analysis and data filtering  
✅ Attack surface enumeration  

---

## Tools & Commands Reference

```bash
# Basic port scan
nc -vz [TARGET_IP] [PORT]

# Multi-port scan
nc -vz [TARGET_IP] [PORT1] [PORT2] [PORT3]

# Range scan
nc -vz [TARGET_IP] [START_PORT]-[END_PORT]

# View scan results
cat scan_[TARGET_IP].txt

# Filter open ports only
grep "succeeded" scan_[TARGET_IP].txt
```

---

## Conclusion

Successfully developed automated port scanning capabilities using Bash scripting and Netcat. The tools created provide flexible, repeatable network reconnaissance with comprehensive logging and filtering. 
