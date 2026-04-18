# Session-Hijacking-Demonstration-using-Burp-Suite
# 🔐 Session Hijacking using Burp Suite

## 📌 Overview

This project demonstrates how session hijacking works by intercepting HTTP requests and reusing session cookies using Burp Suite.

## 🎯 Objective

To understand how attackers exploit session management vulnerabilities and how sessions can be hijacked without credentials.

## 🛠️ Tools Used

* Burp Suite
* Web Browser (Chrome/Firefox)
* Test Web Application

## ⚙️ Steps Performed

1. Intercepted login request using Burp Suite
2. Captured session cookie from HTTP request
3. Sent request to Repeater
4. Replayed request using same session cookie
5. Gained access without login credentials

## ⚠️ Key Concept

Session ID acts as proof of authentication. If stolen, attackers can impersonate users.

## 🔒 Prevention

* Use HTTPS
* Secure cookies (HttpOnly, Secure flags)
* Session timeout
* Regenerate session IDs after login

## 📚 Conclusion

This project highlights the importance of secure session management and demonstrates how attackers exploit weak implementations.
