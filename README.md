# SOC-Linux-Hardening-Lab
Practical lab for detecting brute-force attacks via SSH and log auditing

## Author
- **Name:** Nacho
- **Professional Focus:** Cybersecurity Analysis | Technical Auditing
- **Certifications:** Cisco Certified Support Technician (CCST) 100-160

---

## 1. Executive Summary
This technical report covers the simulation, detection, and analysis of sequential credential-guessing attempts targeting the SSH interface (Port 22). By executing a loop to inject 15 login attempts using dynamic, non-existent identities, this lab audits how the Linux security subsystem tracks manual interaction and logs authentication failures, extracting key Indicators of Compromise (IoCs).

## 2. Environment & Architecture
* **Hypervisor:** UTM Engine (Native Apple Silicon Virtualization)
* **Host Hardware:** MacBook Air M1 (2020), 16 GB RAM
* **Target Server (Victim):** Ubuntu Server ARM64 (`pcnacho`)
* **Framework Mapping:** MITRE ATT&CK T1110 (Credential Access / Brute Force)

## 3. Attack Simulation Phase
To simulate multiple connection attempts without manually typing every single command, a bash loop was used to target localhost. The loop cycles through users `fake_user1` to `fake_user15`. By redirecting standard input with `< /dev/null`, the system processes the empty password input, forcing a manual step to cycle through each connection prompt:

```bash
for i in {1..15}; do ssh -o ConnectTimeout=1 -o PubkeyAuthentication=no -o PreferredAuthentications=password -o StrictHostKeyChecking=no fake_user$i@localhost < /dev/null; done
```

---

## 4. SOC Investigation & Log Results
To make sure I had a clean environment for this test, I used the `truncate` command to clear the old logs first. This allowed me to see only my new attempts without any extra background noise.

I executed the loop and manually pressed ENTER for each password prompt to register the failed attempts. Then, I used the `grep` tool to find all the password failures inside the authentication file:

```bash
sudo grep "Failed password" /var/log/auth.log
```

### Live Evidence / Proof of Concept (PoC)

<img width="1430" height="671" alt="brute force 1" src="https://github.com/user-attachments/assets/56f07602-96bf-4d90-8136-f9363c788d91" />

### Technical Log Analysis
Looking at the 15 lines generated inside my server (`pcnacho`), I can verify these important facts:

1. **Sequential Logging:** The system successfully created 15 clean log lines, tracking users from `fake_user1` to `fake_user15`.
2. **Process Tracking (PID):** For every manual attempt, Linux opened a different Process ID (`sshd[PID]`). This shows how the system allocates resources every time someone tries to connect.
3. **Target Identification:** The logs clearly state "Failed password for invalid user", meaning the system correctly detects when someone is trying to guess accounts that do not exist on the machine.

---

## 5. Next Steps for Hardening
To prevent people from trying to guess passwords on this server, the best security practices are:
* **Turn off password logins:** Edit `/etc/ssh/sshd_config` and set `PasswordAuthentication no`. This forces the use of secure SSH keys.
* **Install Fail2Ban:** This tool will automatically block any IP address after 3 or 5 failed connection attempts, preventing manual or automated spamming.

---

## Phase 2: Active Mitigation with Fail2Ban

Following the initial analysis, a proactive defense strategy was implemented by deploying Fail2Ban to dynamically mitigate brute-force threats at the firewall level.

### Security Policy Configuration (`jail.local`)
A strict security profile was established for the `sshd` service:
* **`maxretry = 3`**: Maximum number of failed authentication attempts permitted before action is taken.
* **`findtime = 5m`**: The time window monitored for consecutive failures.
* **`bantime = 10m`**: The duration for which an offending IP address is isolated at the firewall level.

### External Simulation and Response
To validate the configuration, the brute-force script was executed from an external host (the host machine), ensuring the system did not trigger its default internal bypass rule (`ignoreself`).

1. **Detection and Correlation:** Fail2Ban successfully parsed the sequential `Failed password` lines generated in `/var/log/auth.log`.
2. **Automated Blocking:** Upon reaching the 3rd failed attempt, the host IP was dynamically dropped by the firewall. The control command `sudo fail2ban-client status sshd` confirmed the active mitigation:
   * `Currently banned: 1`
   * `Total banned: 1`
3. **Audit Verification:** The containment event was verified within the tool's dedicated log file (`/var/log/fail2ban.log`), showing the explicit ban notice for the external IP.

<img width="1403" height="590" alt="fail2ban" src="https://github.com/user-attachments/assets/cd8ac418-46fc-4dbe-87d4-6843b3a6aac0" />

### Incident Response (Manual Unban)
The procedure for managing false positives or authorized user lockouts was validated using the Fail2Ban client command:

```bash
sudo fail2ban-client set sshd unbanip <BANNED_IP>
```
Result: Connectivity was immediately restored, and the system telemetry returned the `Currently banned` counter back to 0
