# Linux Log Structure and Analysis

## Introduction

Linux logs are records of events occurring within a system. They are essential for monitoring, troubleshooting, incident response, and security analysis.

Most Linux logs are stored in plain text format and follow the Syslog standard.

---

## Syslog Format

### Standards
- RFC 3164 (Legacy BSD Syslog)
- RFC 5424 (Modern Standard)

### Example Log Entry
```

Mar 19 10:15:32 server1 sshd[1234]: Failed password for root from 192.168.1.10 port 22

```

### Log Structure
Each log line represents a single event and typically includes:

- **Timestamp** → Time of event (no year in RFC 3164)
- **Hostname** → System generating the log
- **Application/Service** → Source (e.g., sshd, cron, nginx)
- **Process ID (PID)** → Unique process identifier
- **Message** → Event details (user, IP, action)

---

## Importance of Each Field

- **Timestamp** → Helps in timeline analysis and incident correlation  
- **Hostname** → Identifies the source system  
- **Application** → Indicates affected service  
- **PID** → Helps track process-level activity  
- **Message** → Contains security-relevant data (IP, user, action)

---

## Limitations of Syslog (RFC 3164)

- No year in timestamp  
- Unstructured format  
- Difficult to parse automatically  

---

## Severity Levels (Log Levels)

| Level     | Description              |
|----------|--------------------------|
| DEBUG    | Detailed information     |
| INFO     | Normal operations        |
| WARNING  | Unusual events           |
| ERROR    | Issues occurred          |
| CRITICAL | Serious system failures  |

---

## Facility Codes

Facilities indicate the source of the log:

| Code | Facility   | Description                |
|------|-----------|----------------------------|
| 0    | kern      | Kernel logs                |
| 1    | user      | User processes             |
| 2    | mail      | Mail system                |
| 3    | daemon    | Background services        |
| 4    | auth      | Authentication/security    |
| 5    | syslog    | Syslog internal            |
| 10   | authpriv  | Secure authentication logs |
| 15   | cron      | Scheduled jobs             |
| 16-23| local0-7  | Custom use                 |

---

## Priority Calculation

Priority determines the importance of a log:

```

Priority = (Facility × 8) + Severity

```

Example:
- Facility = auth (4)
- Severity = error (3)

Priority = (4 × 8) + 3 = 35

---

## RFC 5424 (Advanced Format)

Example:
```

<34>1 2026-03-19T10:15:32Z server1 sshd 1234 ID47 [exampleSDID@32473] Failed password

```

### Structure:
- Priority
- Version
- Full timestamp (with year)
- Hostname
- Application
- PID
- Message ID
- Structured metadata
- Event message

---

## Log Types in Linux

| Log Type            | Location                  |
|---------------------|---------------------------|
| System Logs         | /var/log/syslog           |
| Authentication Logs | /var/log/auth.log         |
| Kernel Logs         | /var/log/kern.log         |
| Web Logs            | /var/log/apache2, nginx   |

---

## Journald (Modern Logging System)

Modern Linux systems use **journald**, which stores logs in binary format.

### Features:
- Structured logging (key-value pairs)
- Includes metadata
- More secure than plain text logs

### Example Fields:
```

_TIMESTAMP=...
_HOSTNAME=server1
_SYSTEMD_UNIT=sshd.service
_PID=1234
_MESSAGE=Failed password

```

---

## Syslog vs Journald

| Feature     | Syslog | Journald |
|------------|--------|----------|
| Format     | Text   | Binary   |
| Structure  | Simple | Structured |
| Readability| Easy   | Requires tool |
| Tools      | cat, grep | journalctl |

---

## Common Log Commands

- View logs:
```

cat /var/log/syslog

```

- Live monitoring:
```

tail -f /var/log/syslog

```

- Search logs:
```

grep "Failed password" /var/log/auth.log

```

- View journald logs:
```

journalctl -u ssh

```

---

## Log Flow in Linux

```

Application → syslog/journald → /var/log → Forwarder → SIEM

````

### Components:
1. Application → Generates logs  
2. Syslog daemon (rsyslog/syslog-ng) → Collects logs  
3. Storage → /var/log  
4. Forwarding → Sent to SIEM  

---

## Log Encoding and Transmission

### Formats:
- Plain text (Syslog)
- JSON (Modern systems)
- Binary (Journald)

### Protocols:
- UDP → Fast but unreliable  
- TCP → Reliable  
- TLS → Secure  

---

## SIEM Perspective (Parsed Logs)

Even if logs appear as text, SIEM tools parse them into structured data:

```json
{
  "timestamp": "2026-03-19T10:15:32",
  "host": "server1",
  "program": "sshd",
  "pid": 1234,
  "event": "Failed password",
  "user": "root",
  "ip": "192.168.1.10"
}
````

Tools like Splunk, ELK, and QRadar use this structure for analysis.

---

## Role of RFC (Request for Comments)

RFCs define standards for:

* Log formats
* Field structures
* Communication protocols

They ensure:

* Consistency across systems
* Compatibility with SIEM tools
* Standardized logging practices

---

## Security Relevance

Understanding log structure is critical for:

* Detecting attacks (e.g., brute force, XSS attempts)
* Incident investigation
* Threat hunting
* SIEM rule creation
* Correlating events across systems

---

## Conclusion

Linux logging plays a vital role in cybersecurity. A strong understanding of log formats, structures, and analysis techniques is essential for roles in SOC, threat detection, and security engineering.

---

## Author

Snehal Kasliwal
Cybersecurity Enthusiast
