# Investigating and Responding to Security Incidents

A hands-on incident response lab where I investigated a compromised blog server, contained the incident, recovered the system, and added monitoring to help prevent it from happening again.

## Overview

Incident response plans (IRPs) are needed to bring operations back to normal after a security incident. Most IRPs follow similar phases: Preparation, Identification, Containment, Investigation, Eradication, Recovery, and Lessons Learned. In this lab, I followed those phases using a SIEM and an incident case management platform.

## Tools Used

- **Wazuh**: SIEM used for file integrity monitoring (FIM) and log analysis
- **TheHive**: incident response platform used for case templates and task tracking
- **nginx**: load balancer configuration used to contain the compromised server
- **Linux command line**: ssh, scp, grep, sed, ssh-keygen
- **PowerShell**: file hash comparison

## What I Did

### 1. Reviewed the SIEM configuration
Checked the Wazuh agents, confirmed the log files were being collected, and verified that real time file integrity monitoring was enabled for the blog directory through the default group's `agent.conf`.

### 2. Identified the scope
Reloaded the blog and found that only one of the two origin servers was serving a suspicious link. I created a case in TheHive from the website compromise template and logged each task.

### 3. Contained and investigated
- Disabled the affected origin server in the nginx load balancer configuration
- Used Wazuh FIM events to find that `blog.elf` had been modified
- Used `decoder.name:sshd` events to find the SSH key fingerprint used to log in
- Matched the fingerprint against the `authorized_keys` file with `ssh-keygen -lf`

### 4. Recovered
Restored the blog program from a backup, ran the update script, and put the server back into the load balancer.

### 5. Investigated the root cause
Compared the hashes of the backup and current `blog.elf` to confirm it had been altered, then searched the SSH logs with `grep` for the suspect IP address to trace the login activity.

### 6. Prevented it from happening again
- Added real time monitoring for `/etc/nginx/sites-enabled` on the DataServer through the Wazuh default group configuration
- Removed the compromised public key from `authorized_keys` on the servers
- Added remediation tasks to the TheHive case template: revoke the compromised credentials and add firewall rules to block untrusted SSH connections

## Key Takeaways

- Logs and monitoring are only useful if they are configured before an incident happens.
- Log files on a compromised machine can't always be trusted, so comparing hashes against a known good backup matters.
- Incident response is more than removing the threat. It requires containing the damage, finding the root cause, recovering safely, and documenting each step.

## Skills Demonstrated

Incident response, SIEM analysis, file integrity monitoring, log analysis, SSH key management, load balancer configuration, case management

## Note

This was completed in a virtual lab environment as part of my Cybersecurity Systems coursework at St. John's University. All systems and IP addresses are from the lab.
