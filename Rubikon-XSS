# Vulnerability Disclosure Report

## 1. Introduction
A **Reflected Cross-Site Scripting (XSS)** vulnerability was identified in **Rubikon Banking Solution v4.0.3**, developed by **Neptune Software Group**.  
The flaw exists in the *"Search for Customers Information"* feature and could allow attackers to execute arbitrary JavaScript in a user’s browser, compromising session data and user accounts.

---

## 2. Vulnerability Details

- **Vulnerability Type:** Reflected Cross-Site Scripting (CWE-79)  
- **Affected Component:** `/applicationhome.sn/?dispatchMethod=loadMainFrame`  
- **Affected Product:** Rubikon Banking Solution v4.0.3  
- **Vendor:** Neptune Software Group  

### Steps to Reproduce
1. Log into the application and navigate to *Search for Customers Information*.  
2. Intercept a request to the endpoint above.  
3. Inject a payload such as:  

4. The injected script executes in the victim’s browser.

---

## 3. Impact
- Execution of arbitrary JavaScript in the user’s session.  
- Theft of cookies or session tokens.  
- Potential redirection or phishing attacks.  

---

## 4. Recommended Remediation
- Sanitize and encode all user-supplied input before rendering.  
- Enforce a **Content Security Policy (CSP)** to restrict script execution.  
- Validate parameters to accept only expected formats.  
- Conduct regular XSS-focused security testing.

---

**Report Author:** Security Research Team  
**Date:** October 2025
