## **2025-05-21 – Problems with Traditional Password Authentication (Research)**

🔗 [Full Wiki Documentation](https://github.com/Hunter-420/opake-auth-secure/wiki/Research-Problems-with-Traditional-Password-Authentication)

---

### 📌 **Summary of Work**:

Today, I thoroughly researched the traditional password-based authentication model and identified its core limitations and risks. This sets the foundation for understanding why modern PAKE protocols like OPAQUE are essential for secure authentication.

---

### 📚 **Key Points Covered**:

* **How traditional login works**:

  * User enters username and password
  * Password is hashed (with optional salt)
  * Server compares with stored hash
  * Grants access if hashes match

* **Core problems identified**:

  * 🔐 **Server-side storage risk**: Even hashed passwords can be leaked (e.g., Dropbox 2012 breach).
  * 🧠 **Weak password choices**: Users often pick easily guessable passwords.
  * 🔁 **Password reuse**: Many users reuse passwords across multiple services.
  * 🚨 **Credential stuffing**: Leaked credentials from one site are used to attack others.
  * 🧪 **Offline brute-force attacks**: Once hashes are leaked, attackers can test millions of guesses offline.
  * ❌ **No forward secrecy**: If the database is leaked once, old sessions can be attacked.

---

### 🧠 **What I Learned**:

* Traditional systems put trust in the server not being compromised. If it is, passwords (even hashed) become vulnerable.
* Modern cryptography practices recommend using **key stretching** (e.g., bcrypt, Argon2) and **multi-factor authentication**, but even then, traditional password exchange exposes a large attack surface.
* **OPAQUE** provides a stronger foundation by ensuring:

  * Passwords are never transmitted, even encrypted
  * Authentication is combined with secure key exchange
  * Forward secrecy is built in by design

---

### 📘 **New Concepts Defined**:

| Term                    | Explanation                                                                        |
| ----------------------- | ---------------------------------------------------------------------------------- |
| **Hash Function**       | One-way function that turns a password into a fixed-length string (e.g., SHA-256). |
| **Salt**                | Random value added to a password before hashing to make each hash unique.          |
| **Credential Stuffing** | Using stolen username-password pairs from one site to try on another.              |
| **Offline Brute-force** | Attackers guess passwords locally using stolen hashes and computing power.         |
| **Forward Secrecy**     | Even if long-term keys are compromised, past communications stay safe.             |

---

### 📂 **Sources Referenced**:

* [OWASP Authentication Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Authentication_Cheat_Sheet.html)
* [NIST SP 800-63B Guidelines](https://pages.nist.gov/800-63-3/sp800-63b.html)
* [RFC 4949 – Internet Security Glossary](https://datatracker.ietf.org/doc/html/rfc4949)
* [Dropbox Breach Case Study – CSO Online](https://www.csoonline.com/article/2130877/dropbox-hack.html)

---

### 🔜 **Next Steps**:

* Implement a basic traditional login system using salted hashes.
* Simulate how leaked hashes can be attacked via offline brute-force methods.
* Begin setting up test environment for comparing with PAKE-based systems.

---

