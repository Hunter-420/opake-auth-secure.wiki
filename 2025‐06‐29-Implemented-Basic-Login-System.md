## What I Did Today

1. **Studied traditional login systems and how they work in practice.**

   * Understood the flow: User enters a password → password is salted and hashed → stored in a database.
   * Reviewed how authentication compares a new login password to the stored hash.

2. **Learned how password hashing is implemented in Go.**

   * Used `golang.org/x/crypto/bcrypt` for password hashing.
   * Created utility functions to register and login users securely.

3. **Designed the login system CLI interface.**

   * Simulated registration and login in terminal.
   * Inputs: username and password.
   * Outputs: success/failure based on password match.

4. **Implemented salting and hashing logic.**

   * Generated a cryptographically secure 16-byte salt using `crypto/rand`.
   * Combined salt with password, then hashed the result with `bcrypt`.
   * Stored `username`, `salt`, and `bcrypt hash` in memory (mock database).

5. **Verified correctness with multiple test users.**

   * Registered multiple users with different passwords.
   * Tested both correct and incorrect login attempts.
   * Verified that identical passwords had different hashes due to unique salts.

6. **Documented the task with full code and explanation in the wiki.**

   * ✅ [Task 2 Wiki Page](https://github.com/Hunter-420/opake-auth-secure/wiki/Implement-a-Basic-Traditional-Login-System-%28with-Salted-Hash%29)

---

## 🧠 What I Learned

* **Salting** ensures that two identical passwords do not result in the same hash.
* `bcrypt` internally generates its own salt, but we can append external salt manually for simulation purposes.
* Even with salting and hashing, password databases are vulnerable to offline brute-force if passwords are weak.
* Password hashing should always use **slow** hash functions like `bcrypt`, `scrypt`, or `argon2`.

---

## 🧪 Problems I Faced

| Problem                                                    | How I Solved It                                                                        |
| ---------------------------------------------------------- | -------------------------------------------------------------------------------------- |
| Unsure where to put the salt                               | Read bcrypt RFCs and decided to manually append salt to password string before hashing |
| bcrypt returned an error on comparison                     | Used `bcrypt.CompareHashAndPassword()` correctly by converting inputs to byte slices   |
| Confused between `bcrypt`'s internal salt vs external salt | Realized bcrypt auto-generates salt but we simulated external salt for learning        |

---

## 🧭 Tomorrow's Plan

* Simulate a password database breach.
* Show how an attacker with access to the stored hashes and salts can brute-force weak passwords.
* Use a password list (like `rockyou.txt`) to simulate cracking.
* Record time taken and success rate.

---

## 🔗 References

* 📘 [bcrypt package in Go](https://pkg.go.dev/golang.org/x/crypto/bcrypt)
* 📘 [OWASP Password Storage Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Password_Storage_Cheat_Sheet.html)
* 📘 [NIST SP 800-63B Guidelines](https://pages.nist.gov/800-63-3/sp800-63b.html)
* 📘 [Understanding Salt, Hash, and Authentication](https://auth0.com/blog/adding-salt-to-hashing-a-better-way-to-store-passwords/)

---