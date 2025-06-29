🔗 [Full Wiki Documentation](https://github.com/Hunter-420/opake-auth-secure/wiki/Implement-a-Basic-Traditional-Login-System-%28with-Salted-Hash%29)

---

## 📌 Summary of Work:

Today I implemented a **basic traditional login system** using password hashing with salt. The goal was to simulate how most systems handle user authentication and how salting strengthens password storage. I built a command-line interface to register and authenticate users, demonstrating both the logic and limitations of traditional password mechanisms.

---

## 📚 Key Points Covered:

* Implemented password registration using bcrypt.
* Generated a **cryptographically secure salt** and concatenated it with the user's password.
* Hashed the salted password using `bcrypt.GenerateFromPassword`.
* Stored salt and hash in a simulated in-memory database.
* Implemented login functionality comparing entered credentials to the stored hash using `bcrypt.CompareHashAndPassword`.
* Demonstrated that identical passwords result in different hashes when different salts are used.

---

## 🧠 What I Learned:

* **Salting** prevents precomputed hash attacks (like rainbow tables).
* **bcrypt** internally salts, but using an external salt helped me understand the salting process in depth.
* Even with salting, if passwords are weak (e.g., `123456`), attackers can still brute-force them.
* A secure authentication system must combine salting, strong hash functions, and strong password policies.

---

## 📘 New Concepts Defined:

| Term                       | Explanation                                                                                                                                                                                           |
| -------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Salt**                   | A random string added to a password before hashing to make identical passwords hash differently. Example: if password = `hello123` and salt = `r4nd0m`, then hashed(`hello123r4nd0m`) will be stored. |
| **Hash Function**          | A one-way cryptographic function that transforms input into a fixed-length string.                                                                                                                    |
| **bcrypt**                 | A password hashing function designed to be slow and resistant to brute-force. Automatically handles internal salt, but can also work with external salt for simulation.                               |
| **CompareHashAndPassword** | bcrypt’s method to verify if a plain password matches a stored hashed password.                                                                                                                       |
| **Brute-force attack**     | A method where the attacker tries all possible passwords until one works. Slower hashes + salts help mitigate this.                                                                                   |

---

## 📂 Sources Referenced:

* 🔗 [bcrypt Go Documentation](https://pkg.go.dev/golang.org/x/crypto/bcrypt)
* 🔗 [OWASP Password Storage Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Password_Storage_Cheat_Sheet.html)
* 🔗 [Auth0: Adding Salt to Hashing](https://auth0.com/blog/adding-salt-to-hashing-a-better-way-to-store-passwords/)
* 🔗 [NIST Password Guidelines](https://pages.nist.gov/800-63-3/sp800-63b.html)

---

## 🔜 Next Steps:

* Simulate a **password database leak**.
* Perform an **offline brute-force attack** using a wordlist.
* Log how long it takes to guess a weak password.
* Show how **hash-only** systems (without rate limits) are vulnerable to such attacks.
* Document the attacker’s perspective in a demo to justify the **need for modern PAKE protocols**.

---
