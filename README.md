# Vulnerability Assessment and Penetration Testing (VAPT)

## Objective

The objective of this project was to perform vulnerability assessment and penetration testing on a controlled lab environment using OWASP Juice Shop.

## Tools Used

- Kali Linux
- Nmap
- Burp Suite
- OWASP Juice Shop

## Activities Performed

### 1. Reconnaissance
- IP identification
- Port scanning
- Service enumeration

### 2. Vulnerability Assessment
- HTTP request interception
- Input testing
- Parameter analysis

### 3. Penetration Testing
- SQL Injection testing
- Cross-Site Scripting (XSS) testing

## Scan Commands Used

```bash
nmap 192.168.1.10
nmap -sV 192.168.1.10
nmap -A 192.168.1.10
```

## Vulnerabilities Tested

| Vulnerability | Status |
|---|---|
| SQL Injection | Tested |
| Cross-Site Scripting (XSS) | Tested |
| Open Ports Enumeration | Completed |
| Service Detection | Completed |

## Security Recommendations

- Implement input validation
- Use parameterized SQL queries
- Sanitize user input
- Enable Content Security Policy (CSP)
- Apply least privilege principle

## Skills Learned

- Vulnerability Assessment
- Penetration Testing
- Web Application Security
- HTTP Request Analysis
- Reconnaissance
- Service Enumeration

## Author

Utsav Singh