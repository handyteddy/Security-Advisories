# Vulnerability Disclosure Report

## 1. Introduction
This report details a security vulnerability identified in the **Educare Education Management System**.  
The issue is an **Insecure Direct Object Reference (IDOR)** vulnerability affecting multiple endpoints, which could allow unauthorized users to access sensitive data beyond their access level.

---

## 2. Vulnerability Details

### 2.1 Vulnerability Type
The identified vulnerability is an **Insecure Direct Object Reference (IDOR)**, which falls under the category of **Incorrect Access Control (CWE-284)**.  
This issue arises due to insufficient authorization checks, allowing attackers to manipulate object references and access unauthorized resources.

### 2.2 Affected Endpoints
The following endpoints were found to be vulnerable to IDOR:

1. `GET /server/public/walletmanagement/wallet-user/index/{ID}`
2. `GET /server/public/accounts/get-parent-data/{ID}`
3. `GET /server/public/storage/invoice/{ID}`
4. `GET /server/public/remarks/student-index/222`

### 2.3 Steps to Reproduce
1. Log in as a normal user.  
2. Capture a request to a vulnerable endpoint using a web proxy (e.g., **Burp Suite**, **Postman**).  
3. Modify the object ID in the request (e.g., change `id=212`).  
4. Send the modified request and observe unauthorized access to another user’s data.

### 2.4 Impact
This vulnerability allows an attacker to:
- View or modify sensitive user information without authorization.  
- Access academic records, personal data, invoices, or administrative functions.  
- Potentially escalate privileges if combined with other vulnerabilities.

---

## 3. Recommended Remediation

### 3.1 Short-Term Fix
Implement proper authorization checks on all affected endpoints.  
Ensure that the server validates the request against the authenticated user’s permissions before granting access.

### 3.2 Long-Term Fix
1. **Implement Role-Based Access Control (RBAC):** Ensure that users can only access data they are authorized to.  
2. **Use Secure Object References:** Avoid exposing direct object references (e.g., numerical user IDs). Instead, use secure tokenized references.  
3. **Perform Security Testing:** Regularly test for IDOR vulnerabilities using automated and manual penetration testing.  
4. **Log and Monitor Access:** Implement logging to detect unauthorized access attempts.
