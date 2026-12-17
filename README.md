# Hash Cracking & Salting Lab

An interactive, browser-based cybersecurity explorable that demonstrates cryptographic hashing (real SHA-256 via Web Crypto API), rainbow table vulnerabilities, per-user salting, and key stretching defenses.

🔗 **Play Live:** [https://salihinfosec.github.io/hash-salt-lab/](https://salihinfosec.github.io/hash-salt-lab/)  
💻 **Source Code:** [https://github.com/salihinfosec/hash-salt-lab](https://github.com/salihinfosec/hash-salt-lab)

## ✨ Features

- **Real-Time SHA-256 Hashing:** Runs natively in your browser using the Web Crypto API—no backend or external libraries required.
- **Per-User Salting Toggle:** Instantly see how adding a unique random salt changes identical passwords into completely different hashes.
- **Key Stretching Slider:** Adjust iteration rounds to visualize how slow hashing protects against high-speed GPU cracking.
- **Database Exposure Simulator:** Compare Alice's and Bob's stored hashes side by side to understand why duplicate passwords leak without salts.
- **Live Attack Console:** Run a simulated dictionary / rainbow-table attack against the active hash and measure recovery time.

## 🛠️ Tech Stack

- **HTML5** (semantic layout)
- **CSS3** (responsive grid, CSS custom properties, dark theme)
- **Vanilla JavaScript** (ES6+, Web Crypto API)

## 📄 License & Copyright

© 2026 Mohammed Salih P. All rights reserved.
