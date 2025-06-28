📁 `wiki/Research-Traditional-Password-Issues`

---

### 🧭 Objective

To critically examine the security weaknesses of traditional password-based authentication systems, understand the types of attacks they are vulnerable to, and identify the motivations for adopting modern protocols like [OPAQUE (RFC 9380)](https://datatracker.ietf.org/doc/html/rfc9380).

---

## 🔐 1. Overview of Traditional Authentication

Traditional password-based authentication typically follows this flow:

1. User selects a password and submits it to the server during registration.
2. The server stores a *cryptographic hash* of the password (optionally salted).
3. During login, the user submits the password again; the server hashes it and compares it to the stored value.

> This architecture has been the standard for decades but suffers from fundamental design flaws that make it inadequate for modern threat models.

---

## ❌ 2. Problems with Traditional Password Authentication

---

### 2.1 Weak or Reused Passwords

* **Problem**: Users often choose low-entropy passwords (e.g., `password123`, `admin`) or reuse them across multiple services.
* **Attack Vector**: This enables **credential stuffing** attacks.
* **Real Incident**: The 2012 [LinkedIn breach](https://www.troyhunt.com/observations-and-thoughts-on-the-linkedin-data-breach/) exposed over 117 million email-password combinations, many reused elsewhere.

> 🔎 **Credential Stuffing**: Automated login attempts using leaked credentials from one service to access another.
> 📖 Ref: OWASP [Credential Stuffing Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Credential_Stuffing_Prevention_Cheat_Sheet.html)

---

### 2.2 Offline Brute-Force Attacks

* **Problem**: Even if passwords are hashed (e.g., with SHA-1 or MD5), attackers can perform **offline brute-force** attacks once they steal the database.
* **Why?** Hashing is fast and reversible by exhaustive search if the password is weak.
* **Best Practice**: Use **slow** hashing algorithms like `bcrypt`, `scrypt`, or `Argon2`.

> 🔎 **Offline Brute-Force Attack**: An attacker uses powerful hardware to try billions of guesses per second.
> 📖 Ref: [OWASP Password Storage Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Password_Storage_Cheat_Sheet.html)

---

### 2.3 Phishing Vulnerability

* **Problem**: Users submit their passwords to whatever website asks—real or fake.
* **Phishing** remains the top initial access technique used in breaches (Verizon DBIR 2023).
* **Lack of Server Authentication**: Traditional flows do not allow users to verify the server identity, making it easy to fall for phishing.

> 🔎 **Phishing**: A social engineering attack that tricks users into entering credentials on fake sites.
> 📖 Ref: [NIST SP 800-63B 5.2.5](https://pages.nist.gov/800-63-3/sp800-63b.html#verifimpers)

---

### 2.4 No Mutual Authentication

* **Problem**: Users prove who they are to the server, but the server does not prove it is authentic to the user.
* **Consequence**: Leaves room for **man-in-the-middle (MitM)** and phishing-style spoofing attacks.

> 🔎 **Mutual Authentication**: Both the client and the server verify each other’s identity (as used in OPAQUE, TLS with client certs, etc.).
> 📖 Ref: [RFC 8446 (TLS 1.3)](https://datatracker.ietf.org/doc/html/rfc8446#section-2)

---

### 2.5 Stored Password-Equivalent Data

* **Problem**: Even though servers don’t store plaintext passwords, they store **verifier hashes**, which are still valuable for attackers.
* If a breach occurs, attackers can launch **offline dictionary attacks** without contacting the server.

> 🔎 **Password Verifier**: A derived value from the password (usually a hash), stored on the server and compared during login.
> 📖 Ref: [RFC 2945 - SRP Protocol](https://datatracker.ietf.org/doc/html/rfc2945)

---

## 💥 3. Case Studies: Real-World Failures

| Platform     | Year | Vulnerability                      | Outcome                                |
| ------------ | ---- | ---------------------------------- | -------------------------------------- |
| **LinkedIn** | 2012 | Unsalted SHA1 hashes               | 117M passwords leaked and cracked      |
| **Adobe**    | 2013 | Encrypted but not hashed passwords | 150M accounts leaked, poorly encrypted |
| **RockYou**  | 2009 | Plaintext password storage         | 32M plaintext passwords leaked         |
| **Dropbox**  | 2012 | Reused LinkedIn passwords          | Developer accounts compromised         |

> 📖 Ref: [HaveIBeenPwned Breach Archive](https://haveibeenpwned.com/PwnedWebsites)

---

## ✅ 4. Summary: Key Problems at a Glance

| Issue                          | Risk Impact                              |
| ------------------------------ | ---------------------------------------- |
| Weak or reused passwords       | Easily guessed or reused in attacks      |
| Hashing without slow functions | Enables rapid brute-force                |
| Phishing                       | Users can’t tell real from fake websites |
| Server stores verifiers        | Hackers can reverse them offline         |
| No mutual authentication       | Client can’t verify server identity      |

---

## 🔎 5. Why This Justifies OPAQUE

Traditional password systems store something equivalent to a secret.
OPAQUE is a **password-authenticated key exchange (PAKE)** protocol that ensures:

* The server stores **no password-equivalent data**.
* The password is never revealed, even if intercepted.
* The server and client both **authenticate each other**.

> 📖 Ref: [OPAQUE Protocol (RFC 9380)](https://datatracker.ietf.org/doc/html/rfc9380)

---

## 🧠 New Terms Glossary (with Examples)

| Term                      | Definition                                                    | Example                                            |
| ------------------------- | ------------------------------------------------------------- | -------------------------------------------------- |
| **Hash**                  | One-way function to scramble input                            | `hash("admin") → a94a8fe5ccb19ba61c4c`             |
| **Salt**                  | Random value added before hashing to prevent duplicate hashes | `hash("admin" + salt)`                             |
| **Brute-force attack**    | Trying every possible password until one works                | Attacker tries `admin`, `admin123`, `admin2024`... |
| **Credential stuffing**   | Using leaked passwords on other sites                         | Using LinkedIn password to try login on Gmail      |
| **Phishing**              | Faking a real login page to steal password                    | `paypa1.com` looks like `paypal.com`               |
| **Mutual Authentication** | Both sides prove identity before proceeding                   | Used in OPAQUE and TLS with client authentication  |

---

## 📘 Recommended Reading

1. [OWASP Password Storage Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Password_Storage_Cheat_Sheet.html)
2. [NIST Digital Identity Guidelines – SP 800-63B](https://pages.nist.gov/800-63-3/sp800-63b.html)
3. [RFC 9380: OPAQUE Protocol](https://datatracker.ietf.org/doc/html/rfc9380)
4. [HaveIBeenPwned](https://haveibeenpwned.com/)
5. [SoK: Password Authentication](https://ieeexplore.ieee.org/document/7958568) (IEEE paper)

