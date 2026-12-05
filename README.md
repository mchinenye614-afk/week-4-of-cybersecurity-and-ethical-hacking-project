# week-4-of-cybersecurity-and-ethical-hacking-project
week four cybersecurity and ethical hacking project
 Black-Box Penetration Testing Assessment

Cybersecurity & Ethical Hacking Internship – NETWORKWALKS

Project Overview

As part of my Week 4 cybersecurity internship training with NETWORKWALKS, I completed a hands-on Black-Box Penetration Testing Assessment involving the Mediroza General Hospital environment.

The objective was to identify potential security vulnerabilities, investigate their impact, demonstrate practical exploitation techniques within the assessment environment, and document findings with recommendations for improving security.

This project provided practical experience in web application security, password recovery, directory investigation, and sensitive data exposure.

Objectives

* Identify potential security vulnerabilities in a target environment.
* Understand how SQL injection can affect web applications.
* Perform PDF password analysis and recovery.
* Investigate exposed directories and accessible information.
* Analyse security risks associated with confidential data exposure.
* Document findings and recommend security improvements.

# 🛠️Tools and Technologies Used - Kali Linux – Penetration testing environment.

🔷SQL Injection Techniques – Web application vulnerability testing.
🔷 Networkwalks Hash Calculator – Password hash analysis.
🔷John the Ripper – Password recovery and auditing.
🔷 Nitro PDF – PDF document security management.

# 🎯Practical Activities

# 🔷SQL Injection

🔷 Tested the hospital’s patient portal for SQL injection vulnerabilities.
🔷 Demonstrated how SQL injection could expose restricted application information.
🔷 Examined the security implications of insufficient input validation.

<img width="1080" height="675" alt="image" src="https://github.com/user-attachments/assets/d67db8d8-968e-4212-947d-c7c6fdb89e4e" />

# 💻PDF Password Recovery

* Used Networkwalks Hash Calculator to analyse PDF password hashes.
* Worked with networkwalks password cracker to recover passwords protecting encrypted PDF documents.
* Explored password security and the importance of strong authentication.

<img width="971" height="1280" alt="image" src="https://github.com/user-attachments/assets/87b33297-868c-49da-89ee-b357ed84c69a" />

<img width="499" height="1080" alt="image" src="https://github.com/user-attachments/assets/604d1de3-da06-435d-a839-7874cba6fcfa" />


# 🛡️ PDF Security

* Used qpdf PDF to remove password protection after successfully recovering the applicable passwords.
* Examined document protection and access-control weaknesses.
  
  <img width="1080" height="675" alt="image" src="https://github.com/user-attachments/assets/b27b3e3e-3068-46a3-84f7-f9efbe16e067" />


# 🔍 Directory Investigation

* Investigated an exposed /old directory on the target website.
* Identified accessible hospital-related information.
* Examined the risks associated with improperly exposed directories.
  
<img width="1280" height="719" alt="WhatsApp Image 2026-12-05 at 14 15 07" src="https://github.com/user-attachments/assets/c801fd60-036d-4400-9058-e2f3771439c7" />

# 🆔 Data Analysis

Retrieved and organized accessible information into two reports:

* Hospital employee salary records.
  <img width="2560" height="482" alt="WhatsApp Image 2026-12-05 at 14 37 19" src="https://github.com/user-attachments/assets/5c0237c3-f576-46b0-9128-e3e8a6ec6f4e" />

* Shareholder details.
 <img width="2560" height="806" alt="image" src="https://github.com/user-attachments/assets/1818b159-6522-45c0-97b8-da4de1580dc1" />
 
This exercise demonstrated the confidentiality risks associated with unintended information exposure.

Key Security Lessons

Through this practical assessment, I gained a better understanding of:

* SQL injection vulnerabilities and their potential impact.
* Password hash analysis and recovery.
* PDF document security.
* Exposed directories and information disclosure.
* Confidential data protection.
* Vulnerability assessment and risk documentation.

Security Recommendations

Based on the security concepts explored, important defensive measures include:

* Implement parameterized SQL queries to prevent SQL injection.
* Apply proper access controls to sensitive directories.
* Disable directory listing on web servers.
* Use strong passwords and secure document encryption.
* Restrict access to confidential employee and shareholder information.
* Conduct regular security assessments and vulnerability testing.

Conclusion

This Week 4 project strengthened my practical understanding of black-box penetration testing and the importance of identifying security weaknesses before they can be exploited.

One major lesson I learned is that even seemingly small security misconfigurations can expose highly confidential information.

The experience improved my ability to investigate vulnerabilities, analyse security risks, document findings, and recommend appropriate security controls.

Another milestone completed in my cybersecurity journey!

⸻

Internship: NETWORKWALKS

Focus Areas: SQL Injection | PDF Password Recovery | Directory Investigation | Data Analysis | Information Security

Note: Practical testing was conducted within the designated training assessment environment.
