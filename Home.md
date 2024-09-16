# Presentation
* We will have skeleton slide deck in class, which will lead to this page.
* All links will be posted here.
* This makes it easier for us to update content for future classes. 
* If there are bugs, students can use Github Issues for submitting fixes.
## Introduction links
* Create CSA account and download the core document.
## THREAT #1: Identity & Access Management
* Concept: Page # 8
* Threat / Vulnerability: 
> Insufficient Identity and Credential Management overprovisioned EC2 and S3 roles for WAF and storage.
> * CWE-288: Authentication Bypass Using an Alternate Path or Channel 
* Company: Capital One
* Attack Detail: Former engineer of AWS with insider knowledge on platform vulnerabilities gained credentials from a misconfigured web application to extract sensitive information from protected cloud folders.
* Impact: Cloud access to 106 million records were exfiltrated.
* Link: https://krebsonsecurity.com/tag/capital-one-breach/
### SOLUTION #1: User authentication, authorization, multi-factor authentication, and activity monitoring
* Link: https://aws.amazon.com/iam/features/mfa/
* Prerequisites: phone / fido 
* Demonstration: 
* Deployment: 
* Execution - Process: 
## THREAT #2 Misconfiguration
* Concept: Misconfiguration and Inadequate Change Control - The Dow Jones Watchlist database was deployed in AWS without password protection no one verify this database configuration. Actor: An authorized 3rd party vendor for Dow Jones failed to password protect an AWS-hosted Elasticsearch database belonging to Dow Jones.
* Threat / Vulnerability: 
* 	CVE: NONE
* 	CWE: 16 (not specific enough)
* Company: Dow Jones
* Link: https://techcrunch.com/2019/02/27/dow-jones-watchlist-leak/

### SOLUTION #2: Change control practices, Baseline configuration, best practices. Can you test for these flaws across entire environment? 
* Link:
* https://aws.amazon.com/config/
* https://aws.amazon.com/inspector/
* Prerequisites: Understanding https://aws.amazon.com/architecture/
* Demonstration: 
* Deployment: 
* Execution - Process: 