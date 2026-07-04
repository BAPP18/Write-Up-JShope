```markdown
# OWASP Juice Shop - Pentest Lab Installation Guide

## Overview

OWASP Juice Shop is a deliberately insecure web application designed for
security training and penetration testing practice. It contains 100+
challenges covering the OWASP Top 10 vulnerability categories.

---

## Prerequisites

- Docker Desktop installed and running
- Minimum 256 MB RAM, 300 MB free disk space
- Recommended: 384 MB RAM, 800 MB free disk space

---

## Installation

### Pull Docker Image

```powershell
docker pull bkimminich/juice-shop
```

### Run Container

```powershell
docker run -d --name juice-shop -p 127.0.0.1:3000:3000 bkimminich/juice-shop
```

### Verify Installation

Open browser and navigate to:

```
http://localhost:3000
```

---

## Accessing the Application

| Resource         | URL                              |
|------------------|----------------------------------|
| Juice Shop App   | http://localhost:3000             |
| Score Board      | http://localhost:3000/#/score-board |

---

## Docker Commands Reference

### Check Container Status

```powershell
docker ps --filter name=juice-shop
```

### Stop Container

```powershell
docker stop juice-shop
```

### Start Container

```powershell
docker start juice-shop
```

### Restart Container

```powershell
docker restart juice-shop
```

### View Logs

```powershell
docker logs juice-shop
docker logs -f juice-shop    # real-time logs
```

### Remove Container

```powershell
docker rm -f juice-shop
```

### Full Reset (Fresh Start)

```powershell
docker rm -f juice-shop
docker run -d --name juice-shop -p 127.0.0.1:3000:3000 bkimminich/juice-shop
```

---

## Vulnerability Categories

| Category                  | Description                              |
|---------------------------|------------------------------------------|
| Injection                 | SQL, NoSQL, Command, LDAP Injection      |
| Broken Authentication     | Brute Force, JWT Issues                  |
| Sensitive Data Exposure   | Data leaks, Deprecated Headers           |
| XXE                       | XML External Entity Attacks              |
| Broken Access Control     | IDOR, Privilege Escalation               |
| XSS                       | Reflected, Stored, DOM XSS              |
| Security Misconfiguration | Missing security headers, debug mode     |
| Vulnerable Components     | Known vulnerable libraries               |
| Cryptographic Issues      | Weak hashing, Insufficient entropy       |

---

## Testing Tools

| Tool          | Purpose                                |
|---------------|----------------------------------------|
| Burp Suite    | Intercept and modify HTTP requests     |
| Browser DevTools | Inspect source code, network, cookies |
| Postman/cURL  | API endpoint testing                   |

---

## Troubleshooting

### Problem: Port 3000 already in use

```powershell
# Find process using port 3000
netstat -ano | findstr :3000

# Run on different port
docker rm -f juice-shop
docker run -d --name juice-shop -p 127.0.0.1:3001:3000 bkimminich/juice-shop
```

### Problem: Container keeps crashing

```powershell
# Check logs for error
docker logs juice-shop --tail=50

# Restart container
docker restart juice-shop
```

### Problem: Application not accessible

```powershell
# Verify container is running
docker ps --filter name=juice-shop

# Restart Docker Desktop, then restart container
docker restart juice-shop
```

### Problem: Database corrupt after heavy attack

```powershell
# Juice Shop has self-healing feature, just restart
docker restart juice-shop
```

---

## Shutting Down

### Pause (data preserved)

```powershell
docker stop juice-shop
```

### Resume

```powershell
docker start juice-shop
```

### Complete Removal

```powershell
docker rm -f juice-shop
```

---

## Notes

- **Single-user restriction**: Use one instance per person for consistent
  progress tracking
- **Self-healing**: Database resets automatically on restart
- **Optional features**: AI Chatbot and Web3 challenges require additional
  setup (Ollama and Alchemy API)
- **Default credentials**: None required, register a new account

---

## License

This lab is based on OWASP Juice Shop, licensed under Creative Commons
Attribution-NonCommercial-NoDerivatives 4.0 International License.
```
