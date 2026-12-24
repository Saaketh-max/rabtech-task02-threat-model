# Rules of Engagement (RoE)

## 1. Engagement Overview & Written Authorization
* **Engagement Name:** Local Vulnerable Lab Security Assessment (Task 02)
* **Security Tester:** D.V.S. Saaketh
* **Lab Owner:** D.V.S. Saaketh
* **Authorization Statement:** As the sole owner and administrator of the local hardware and containerized lab environment, I grant explicit written authorization to perform security testing strictly against the In-Scope assets listed in `authorized-lab-assets.csv`.

## 2. Scope & Exclusions
* **In-Scope:** `http://127.0.0.1:3000` (OWASP Juice Shop container `65bb925a3156`) and its internal SQLite database.
* **Out-of-Scope:** Host operating system, local Wi-Fi router, ISP infrastructure, and any external public IP addresses or domains.

## 3. Authorized Test Windows
* **Dates:** December 24, 2026 - December 31, 2026
* **Time Window:** 09:00 IST - 21:00 IST daily.

## 4. Authorized vs. Prohibited Techniques
* **Authorized:** Port scanning (Nmap), packet capture (Wireshark), web proxy inspection (Burp Suite), and OWASP Top 10 vulnerability testing.
* **Prohibited:** Destructive malware/ransomware, Denial of Service (DoS) attacks that crash the host machine, and any scanning outside `127.0.0.1`.

## 5. Evidence Handling & Data Protection
* All screenshots, logs, and PCAP files will be stored in an isolated local folder.
* Any sensitive host details or personal IPs will be redacted before uploading reports to GitHub.
* Lab containers and temporary evidence will be wiped upon completion of the internship.

## 6. Escalation & Emergency Stop Conditions
Testing must **immediately stop** if any of the following occur:
1. Network traffic accidentally leaves the local loopback/container network.
2. The host machine experiences critical CPU/memory exhaustion or instability.
3. Any unintended system or file outside the Docker container is modified.
* **Escalation Contact:** Lab Owner / Internship Mentor (immediate halt and incident review).
