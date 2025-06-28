## 1. Objective

Build a traditional password authentication system with salted hashing. Understand how salt improves security, but also why **brute-force attacks remain possible** even with salted hashes.

---

## 2. Background & Importance

### Why not store plain passwords?

* Storing plain text passwords is **dangerous** — if the database leaks, all passwords are immediately compromised.
* Storing **only hashed passwords** improves security but is still vulnerable to **rainbow table attacks** (precomputed hash dictionaries).

### What is Salt and Why?

* A **salt** is a **random value added to the password** before hashing.
* Salt ensures the same password results in different hashes across users.
* Salt prevents use of precomputed hash tables (rainbow tables).
* Salt is **not secret**; it is stored alongside the hash.

---

## 3. How Salt Works (Detailed Explanation)

Incorrect assumption:

```plaintext
HASHED_PASSWORD = hash(password) + salt
```

**Correct understanding:**

Salt is integrated **inside the hashing function**:

```plaintext
HASHED_PASSWORD = hash(password + salt)
```

Or in bcrypt, the salt is part of the hashing process and embedded in the resulting hash string.

---

### Example of bcrypt hash format:

```
$2a$10$Cjv5VrkMiOQcmX8smVP6gu2PlFV4IhAj0t8RocF6OR5Ly.O1PvZyG
```

* `$2a$` — bcrypt version
* `10$` — cost factor (work factor)
* `Cjv5VrkMiOQcmX8smVP6gu` — **salt (22 base64 characters representing 16 bytes)**
* Remaining — hashed password

---

## 4. Salt Length & Identification

| Algorithm | Salt Size          | Salt Encoding                  |
| --------- | ------------------ | ------------------------------ |
| bcrypt    | 16 bytes (128-bit) | base64 encoded (22 characters) |
| scrypt    | 16–32 bytes        | base64                         |
| Argon2    | 16–32 bytes        | base64                         |

The **salt is not secret** and is stored within the hash string. For bcrypt, you can extract the salt like:

```go
salt := bcryptHash[7:29] // substring containing the salt
```

---

## 5. Brute-force Attack Explanation with Salt

Even though salt prevents precomputed attacks, **it does not stop brute-force attacks**. Why?

* Attacker steals the full hash from the database (including salt).
* Attacker tries password guesses:

  * For each guess, attacker hashes guess + known salt.
  * Compares output with stolen hash.
  * If match, password is cracked.

bcrypt slows this process significantly (e.g., \~100ms per guess), but:

* For weak or common passwords, brute-force is still **feasible**.
* Strong passwords increase time required exponentially.

---

## 6. Code Demo in Go (Registration, Login & Brute-force)

```go
package main

import (
    "fmt"
    "log"
    "golang.org/x/crypto/bcrypt"
)

var users = map[string][]byte{} // Simulated user database: username → hashed password

// Register user: generate bcrypt hash (salt included automatically)
func register(username, password string) {
    hash, err := bcrypt.GenerateFromPassword([]byte(password), bcrypt.DefaultCost)
    if err != nil {
        log.Fatal(err)
    }
    users[username] = hash
    fmt.Println("User registered:", username)
}

// Login user: verify password against stored bcrypt hash
func login(username, password string) {
    hash, exists := users[username]
    if !exists {
        fmt.Println("User not found")
        return
    }
    err := bcrypt.CompareHashAndPassword(hash, []byte(password))
    if err != nil {
        fmt.Println("❌ Incorrect password")
    } else {
        fmt.Println("✅ Login successful")
    }
}

// Brute-force simulation: tries a list of guesses against a hash
func bruteForce(hash []byte, guesses []string) {
    for _, guess := range guesses {
        if bcrypt.CompareHashAndPassword(hash, []byte(guess)) == nil {
            fmt.Println("💣 Password cracked:", guess)
            return
        }
    }
    fmt.Println("❌ Brute-force failed")
}

func main() {
    register("alice", "hello123")
    login("alice", "wrongpass")
    login("alice", "hello123")

    // Simulate attacker brute-force on alice's hash
    guesses := []string{"123456", "password", "hello123", "letmein"}
    fmt.Println("\nStarting brute-force simulation...")
    bruteForce(users["alice"], guesses)
}
```

**Output:**

```
User registered: alice
❌ Incorrect password
✅ Login successful

Starting brute-force simulation...
💣 Password cracked: hello123
```

---

## 7. Key Terminology & Concepts

| Term                    | Explanation                                                                               |
| ----------------------- | ----------------------------------------------------------------------------------------- |
| **Salt**                | Random string added to password before hashing to ensure unique hashes                    |
| **Hash**                | Fixed-length output from a cryptographic hash function (e.g., bcrypt hash)                |
| **bcrypt**              | Slow, adaptive hashing algorithm that incorporates salt and a cost factor                 |
| **Offline brute-force** | Attack where attacker guesses passwords against stolen hashes, without server interaction |
| **Rainbow tables**      | Precomputed hash tables used to reverse unsalted hashes quickly — prevented by salting    |

---

## 8. Limitations of Salted Hashes & Traditional Password Auth

| Limitation                        | Explanation                                        |
| --------------------------------- | -------------------------------------------------- |
| Salt is public                    | Stored with hash; attacker knows it when DB leaks  |
| Brute-force attacks remain        | Attackers can try guesses offline with salt & hash |
| Slow hashing only delays attacks  | bcrypt slows brute-force but does not prevent it   |
| Weak passwords are vulnerable     | Strong passwords necessary for security            |
| Does not protect against phishing | Server-side or network-level attacks possible      |

---

## 9. Why OPAKE Protocol is Needed (Summary)

* OPAKE (e.g. OPAQUE) never exposes the password or even the password hash to the server.
* Even if the server is breached, offline brute-force is impossible without full protocol interaction.
* It provides **secure password-authenticated key exchange** — combining password security and strong cryptography.

---

## 10. References

* [OWASP Password Storage Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Password_Storage_Cheat_Sheet.html)
* [bcrypt Wikipedia](https://en.wikipedia.org/wiki/Bcrypt)
* [RFC 8018 - PKCS #5](https://datatracker.ietf.org/doc/html/rfc8018)
* [RFC 9380 - OPAQUE Protocol](https://datatracker.ietf.org/doc/html/rfc9380)
* [1Password Blog on bcrypt](https://blog.1password.com/how-we-use-bcrypt/)

---

# FAQ — Traditional Password Authentication Vulnerabilities

It explains **common misunderstandings**, **threat models**, and **attacker capabilities** when traditional authentication is used — even with hashing and salting.

---

### 📌 1. Is the salt secret? Do we need to hide it?

**No**, the salt is not secret and **should not** be treated as such. It's stored alongside the password hash.

> 🔍 **Why it’s okay**: Salt’s purpose is not secrecy, but to ensure that two users with the same password end up with different hashes, thus preventing precomputed attacks like rainbow tables.

---

### 📌 2. If the attacker knows the salt and the hash, can they still brute-force?

✅ **Yes.** The attacker can:

* Take a **dictionary** of common passwords.
* For each guess:

  * Combine it with the known salt.
  * Hash it.
  * Compare with the stolen password hash.

If the guess + salt produces the same hash, the password is cracked.

> 🔐 **Example**:
> If `password123 + salt123 → hashed_value`, then the attacker only needs to find which guess produces `hashed_value` when using `salt123`.

---

### 📌 3. What does a salted hash actually look like?

Let’s use bcrypt as an example:

```
$2a$10$Cjv5VrkMiOQcmX8smVP6gu2PlFV4IhAj0t8RocF6OR5Ly.O1PvZyG
```

* `$2a$` = bcrypt version
* `10` = cost factor (2¹⁰ rounds)
* `Cjv5VrkMiOQcmX8smVP6gu` = base64-encoded 16-byte salt
* The rest is the hashed password

> 🧠 The salt is **embedded** in the hash string — it doesn’t need to be stored separately.

---

### 📌 4. If I hash a password and add a salt, how is brute-force still possible?

An attacker who steals:

* The **salt**
* The **hashed password**
  …can try **every password guess** from a dictionary or brute-force range, hash it with the same salt, and compare.

They don’t need the real password — only to find a match.

---

### 📌 5. What if I use bcrypt or Argon2? Are brute-force attacks still possible?

Yes — but **slowed down massively**.

* bcrypt or Argon2 take **tens or hundreds of milliseconds** per guess.
* This makes trying billions of passwords **infeasible** without a powerful GPU cluster.

> 🛡️ **Defense-in-depth**: Use both strong password policies and slow hashing.

---

### 📌 6. Can attackers brute-force the hash even if they don’t know the salt?

Usually, **yes** — because the salt is often stored **in the same table** as the hash. Even if it's not, if the attacker knows the algorithm and how it was constructed, they can still recover it if embedded (like in bcrypt).

> If you hide the salt, you may slow them slightly, but **it is not a strong defense**.

---

### 📌 7. What is the difference between salt and pepper?

| **Salt**               | **Pepper**                      |
| ---------------------- | ------------------------------- |
| Random per user        | Same secret for all users       |
| Public                 | Secret (stored in code, not DB) |
| Defends rainbow tables | Defends if DB is stolen         |

You can use both — hash(password + pepper + salt), but pepper must be stored securely, e.g., in `.env` or vault.

---

### 📌 8. How long should the salt be?

* Minimum: **16 bytes (128 bits)**
* Randomly generated
* Should be **unique per user**

> 💡 Never reuse salt across users.

---

### 📌 9. How do attackers brute-force passwords offline?

Here’s the attacker’s general process after breaching your database:

1. They extract:

   * `salt`
   * `hashed password`

2. Then:

   * Try a guess like `"123456"`
   * Hash `"123456"` + `salt` using bcrypt/scrypt/Argon2
   * Compare result to stored hash

3. Repeat for **every password guess**

This can be done **offline**, so they’re not rate-limited by the server.

---

### 📌 10. What if the password is strong? Is brute-force still a problem?

Strong passwords (e.g., `u9@!3Qf#2RmJp`) are **very difficult** to brute-force. But if a password is short or found in a password dictionary (like `password`, `123456`, `qwerty`), it will likely be cracked within minutes.

> 🔥 In a leaked hash list, **millions of passwords** were cracked in **less than an hour** due to weak choices.

---

### 📌 11. What is a rainbow table attack?

A **rainbow table** is a precomputed table of common password hashes.
If you don’t use salt, attackers can **instantly look up** a matching hash and recover the password.

> ✅ Salts make rainbow tables useless because they force attackers to compute hashes on the fly.

---

### 📌 12. Can I use SHA-256 with salt manually?

You **can**, but you **shouldn’t**.

SHA-256 is a fast hash, which makes brute-force attacks easier. Always use **slow hashing algorithms** like:

* bcrypt
* scrypt
* Argon2

---

### 📌 13. Are real-world breaches exploiting this?

Yes. Some famous examples:

* **LinkedIn (2012)** – Used unsalted SHA1 hashes.
* **RockYou (2009)** – Stored passwords in plaintext!
* **Adobe (2013)** – Encrypted passwords, not hashed, reused keys.

All were cracked or reverse-engineered quickly after leaks.

---

### 📌 14. Is this why we need OPAQUE or OPAKE protocols?

**Exactly.**
OPAQUE/OPAKE protocols never store password hashes directly. Instead:

* Passwords are used to encrypt credentials (Oblivious Pseudorandom Functions)
* Server doesn’t know the password at rest
* No offline brute-force possible
* Protects users even **after database breach**

---

Would you like this FAQ to be generated as a wiki page or merged into your Task 2 main wiki?

I can also give you a markdown copy to paste directly.

Once this task is complete and understood, move on to:

> **Task 3:** Simulate password database breach and offline brute-force attack — practical demonstration and benchmarking.