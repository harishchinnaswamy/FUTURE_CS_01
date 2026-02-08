# Vulnerability Assessment Report – testphp.vulnweb.com

## Project Overview

This repository contains a read-only web vulnerability assessment report conducted against testphp.vulnweb.com, an intentionally vulnerable web application used for security testing and training purposes. The assessment focuses on identifying common security misconfigurations using strictly passive, non-intrusive techniques.

## Objective

* Analyze a public-facing web application for common security weaknesses
* Classify risks in a business-friendly manner
* Explain issues clearly without unnecessary technical jargon
* Provide practical remediation recommendations
* Demonstrate security consulting skills, not exploitation

## Scope & Ethics

In Scope:

* Publicly accessible, unauthenticated pages of testphp.vulnweb.com
* Passive inspection of HTTP headers and configurations

Out of Scope:

* Authentication testing
* Exploitation or payload injection
* Brute-force attacks
* Denial-of-Service (DoS)
* Any activity that could impact system availability or integrity

No active or intrusive testing was performed.

## Tools Used

* OWASP ZAP (Passive Scan)
* Browser Developer Tools
* Nmap
* Canva

## Methodology

The assessment was conducted using read-only techniques, including passive HTTP header inspection, configuration review, and automated passive scanning. No authentication, exploitation, fuzzing, or active testing was performed.

## Summary of Findings

* Cross-Domain (CORS) Misconfiguration – Medium
* Missing Content Security Policy (CSP) – Medium
* Missing X-Frame-Options – Medium
* Missing HTTP Security Headers – Medium
* Insecure Cookie Configuration – Low
* Server Information Disclosure – Low

## Disclaimer

This assessment was conducted strictly for educational purposes on a deliberately vulnerable test application. No unauthorized testing was performed.

## Author

Harish C
Cybersecurity Analyst (Trainee)
