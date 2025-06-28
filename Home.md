# 🔐 OPAKE Authentication Protocol Project

Welcome to the official wiki of the **OPAKE-based Secure Authentication System**. This project is developed as a **5-credit final year project** in the field of cybersecurity and cryptographic systems. It focuses on implementing and evaluating the **OPAQUE protocol** using **Elliptic Curve Cryptography (ECC)** in the Go programming language.

---

## 📌 Project Overview

### 🎯 Objective  
To design, implement, and benchmark a secure password-authenticated key exchange (PAKE) protocol using **OPAQUE**, comparing it with traditional authentication systems. The system will support multiple ECC curves including **Curve25519**, **P-256**, and **P-384**.

### 📈 Key Features
- Secure registration and login using OPAKE protocol
- ECC-based implementation using multiple curves
- Mitigation of traditional password attack vectors (replay, MITM, brute-force)
- Performance benchmarking (time, CPU, memory, network overhead)
- Comparison with traditional salted-hash authentication
- Written in **Go**, no use of third-party PAKE libraries

---

## 🧱 Project Structure

| Section | Description |
|---------|-------------|
| [Daily Devlog](./Daily-Devlog) | Day-by-day log of development progress |
| [Project Structure](./Project-Structure) | File structure, modules, and directory breakdown |
| [Protocol Design](./Protocol-Design) | Step-by-step OPAKE registration and login flow |
| [Benchmark Results](./Benchmarks) | Performance metrics across ECC curves |
| [Final Report](./Final-Report) | Chapters, references, and diagrams for the final report |

---

## 📜 Technical Stack

- **Language**: Go (Golang)
- **Cryptography**: ECC (Curve25519, P-256, P-384), HMAC, SHA-256
- **Benchmarking Tools**: Go's `testing`, `pprof`, custom logging
- **Version Control**: Git & GitHub
- **Documentation**: GitHub Wiki, Markdown, LaTeX (for report)

---

## 🧪 Traditional vs. OPAKE Authentication

| Feature | Traditional Login | OPAKE Protocol |
|--------|--------------------|----------------|
| Password sent over network | ❌ Yes | ✅ Never |
| Susceptible to DB dump reuse | ✅ Yes | ❌ No |
| Zero-knowledge login | ❌ No | ✅ Yes |
| Requires SSL/TLS only | ✅ Yes | ❌ No (OPAQUE is secure even without TLS) |
| Cryptographic protection | ❌ Weak | ✅ Strong (PAKE + ECC) |

---

## 📅 Timeline Summary

| Phase | Week(s) | Outcome |
|-------|---------|---------|
| Research & Traditional Auth | 1–4 | Understand auth flaws, set up baseline |
| OPAKE Design & ECC Setup | 5–8 | Implement OPAKE with one curve |
| Curve Comparison & Security | 9–12 | Add multiple curves, run tests |
| Benchmarking & Evaluation | 13–16 | Log performance & write analysis |
| Final Docs & Presentation | 17–20 | Finalize report, slides, demo app |

---

## 👨‍🎓 About

**Author**: Nischal Khanal
**Program**: Bachelor of Engineering in Information Technology  
**University**: Pokhara University  
**Supervisor**: Rabinhood Khadka  
**Year**: 2025

---

## 🚀 Get Started

📂 Clone the code repository:  
```bash
git clone https://github.com/hunter-420/opake-auth-secure.git
cd opake-auth-secure
