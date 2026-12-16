# Elevate-Lab-Task-3
# Task 3: Basic Vulnerability Scan

A sample walkthrough of scanning a local machine with Greenbone (OpenVAS) Community Edition on Kali Linux.

> **Note:** The scenario and results below are simulated for learning. No real scan was run.

## Objective

Use a free tool to identify common vulnerabilities on a computer, rank them by severity and suggest fixes.

## Scenario

A Kali Linux virtual machine used for practice has Apache, MySQL, FTP (vsftpd) and SSH running with weak settings.

## Tools

- Kali Linux
- Greenbone (OpenVAS) Community Edition

## Setup

```bash
sudo apt update
sudo apt install gvm -y
sudo gvm-setup        # note the admin password it prints
sudo gvm-check-setup
sudo gvm-start
```

## Scan Steps

1. Open `https://127.0.0.1:9392`, log in as `admin` and wait for the feed sync to finish.
2. Under **Configuration > Targets**, add `127.0.0.1` with port list *All IANA assigned TCP* and alive test *Consider Alive*.
3. Under **Scans > Tasks**, create a task with the *Full and fast* config and start it.
4. When the status is *Done*, open the report and export it as PDF.

## Results (Simulated)

7 findings: 1 High, 4 Medium, 2 Low. Scores are illustrative.

| No. | Finding | Port | Severity | Score | Fix |
|---|---|---|---|---|---|
| 1 | MySQL account with a weak password | 3306/tcp | High | 9.0 | Set a strong password and `bind-address = 127.0.0.1` |
| 2 | Anonymous FTP login allowed | 21/tcp | Medium | 6.4 | Set `anonymous_enable=NO` |
| 3 | HTTP TRACE method enabled | 80/tcp | Medium | 5.8 | Set `TraceEnable Off` |
| 4 | FTP sends logins in cleartext | 21/tcp | Medium | 4.8 | Use SFTP and disable vsftpd |
| 5 | TLS 1.0 and 1.1 enabled | 443/tcp | Medium | 4.3 | Allow only TLS 1.2 and 1.3 |
| 6 | Weak SSH MAC algorithms | 22/tcp | Low | 2.6 | Allow only SHA-2 MACs |
| 7 | TCP timestamps disclosed | general/tcp | Low | 2.6 | Set `net.ipv4.tcp_timestamps=0` if not needed |

## Most Critical Finding

The weak MySQL password is the top priority, because a successful guess allows database records to be read or changed.

## Key Learnings

- Weak configuration can create serious risk.
- Disable services you do not need.
- Rescan after applying fixes to confirm they worked.

## References

- [Greenbone Community Edition on Kali](https://greenbone.github.io/docs/latest/22.4/kali)
- [Kali GVM tool page](https://kali.org/tools/gvm)

## Disclaimer

Scan only systems you own or have permission to test.
