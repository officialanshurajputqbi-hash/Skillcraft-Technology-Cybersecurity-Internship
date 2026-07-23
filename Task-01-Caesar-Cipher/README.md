# 🔐 SkillCraft Technology - Cybersecurity Internship 2026

> **Track Code:** CS (Cyber Security)  
> **Organization:** SkillCraft Technology  
> **Status:** 🟢 Active — Tasks In Progress

---

## 📋 Table of Contents

- [Overview](#overview)
- [Internship Tasks](#internship-tasks)
- [Tech Stack](#tech-stack)
- [Getting Started](#getting-started)
- [Task Details](#task-details)
  - [Task 01: Caesar Cipher Terminal](#task-01-caesar-cipher-terminal-)
  - [Task 02: Image Encryption Tool](#task-02-image-encryption-tool-)
  - [Task 03: Password Strength Checker](#task-03-password-strength-checker-)
  - [Task 04: Keylogger Program](#task-04-keylogger-program-)
- [Screenshots](#screenshots)
- [Author](#author)
- [Acknowledgements](#acknowledgements)

---

## 🎯 Overview

This repository contains all projects, assignments, and deliverables completed during the **SkillCraft Technology Cybersecurity Internship Program 2026**. Each task focuses on practical cybersecurity concepts — from classical cryptography to modern security tools.

All projects feature a **unified hacker/cyberpunk theme** with:
- 🌧️ Matrix rain backgrounds
- 💚 Neon green accents & glow effects
- 🖥️ CRT scanline overlays
- ⚡ Glitch typography animations
- 🎨 Dark terminal-inspired UI

---

## 📋 Internship Tasks

| Task | Topic | Status | File |
|------|-------|--------|------|
| **Task 01** | Caesar Cipher Encryption/Decryption Tool | ✅ Completed | `Task-01/` |
| **Task 02** | Image Encryption via Pixel Manipulation | ✅ Completed | `Task-02/` |
| **Task 03** | Password Strength Assessment Tool | ✅ Completed | `Task-03/` |
| **Task 04** | Basic Keylogger Program | ✅ Completed | `Task-04/` |

---

## 🛠️ Tech Stack

| Technology | Purpose |
|------------|---------|
| **HTML5** | Page structure & semantic markup |
| **CSS3** | Styling, animations, responsive design |
| **JavaScript (ES6)** | Core logic, DOM manipulation, Canvas API |
| **Canvas API** | Matrix rain & pixel manipulation |
| **Google Fonts** | Orbitron & Share Tech Mono typography |

![HTML5](https://img.shields.io/badge/HTML5-E34F26?logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?logo=javascript&logoColor=black)
![Cyber Security](https://img.shields.io/badge/Cyber%20Security-00FF41?logo=hackthebox&logoColor=black)

---

## 🚀 Getting Started

### Option 1: Direct Open (Recommended)
Each task is a **single self-contained HTML file**. Simply open any `.html` file in your browser — no server or internet required!

```bash
# Open any task directly
double-click Task-01/caesar_cipher_terminal.html
```

### Option 2: Local Server
```bash
# Using Python 3
python -m http.server 8000

# Using Node.js
npx http-server -p 8000
```
Then navigate to `http://localhost:8000/`

### Supported Browsers
- ✅ Google Chrome (v90+)
- ✅ Mozilla Firefox (v88+)
- ✅ Microsoft Edge (v90+)
- ✅ Safari (v14+)

---

## 📁 Task Details

---

### Task 01: Caesar Cipher Terminal 🔐

> **Objective:** Create a program that can encrypt and decrypt text using the Caesar Cipher algorithm. Allow users to input a message and a shift value to perform encryption and decryption.

**Features:**
- 🔒 Encrypt plaintext to ciphertext with custom shift (1-25)
- 🔓 Decrypt ciphertext back to plaintext
- 🎚️ Interactive slider for shift value selection
- 📋 One-click copy to clipboard
- 🎯 Animated cipher wheel visualization
- 📊 Real-time operation statistics

**Algorithm:**
```
Encryption:  E(x) = (x + shift) mod 26
Decryption:  D(x) = (x - shift) mod 26
```

**Example (Shift = 3):**
```
Plaintext:  HELLO WORLD
Ciphertext: KHOOR ZRUOG
```

**File:** `Task-01/caesar_cipher_terminal.html`

---

### Task 02: Image Encryption Tool 🖼️

> **Objective:** Develop a simple image encryption tool using pixel manipulation. Support operations like swapping pixel values or applying a basic mathematical operation to each pixel.

**Features:**
- 📤 Upload any image (JPG, PNG, WEBP)
- 🔢 Pixel-level encryption via mathematical operations
  - XOR encryption with key
  - RGB channel swapping
  - Pixel value inversion
- 🔄 Decrypt encrypted images back to original
- 💾 Download encrypted/decrypted images
- 📊 Before/After comparison view
- 🎨 Holographic image preview with scan effects

**Encryption Methods:**
| Method | Description |
|--------|-------------|
| **XOR Cipher** | XOR each pixel RGB value with a key |
| **Channel Swap** | Swap R↔G, G↔B, or R↔B channels |
| **Bit Inversion** | Invert all pixel bits (255 - value) |
| **Mathematical Op** | Add/subtract/multiply pixel values by key |

**File:** `Task-02/image_encryption_tool.html`

---

### Task 03: Password Strength Checker 🔑

> **Objective:** Build a tool that assesses the strength of a password based on criteria such as length, presence of uppercase and lowercase letters, numbers, and special characters.

**Features:**
- 🔍 Real-time password strength analysis
- 📊 Visual strength meter (Weak → Medium → Strong → Very Strong)
- ✅ Criteria checklist with live validation
  - Minimum 8 characters
  - Uppercase letters (A-Z)
  - Lowercase letters (a-z)
  - Numbers (0-9)
  - Special characters (!@#$%^&*)
- ⏱️ Estimated crack time display
- 💡 Smart password suggestions
- 🛡️ Common password vulnerability check
- 📋 Password visibility toggle

**Strength Criteria:**
| Score | Strength | Color | Crack Time |
|-------|----------|-------|------------|
| 0-20 | Very Weak | 🔴 Red | Instant |
| 21-40 | Weak | 🟠 Orange | Seconds |
| 41-60 | Medium | 🟡 Yellow | Minutes/Hours |
| 61-80 | Strong | 🟢 Green | Days/Years |
| 81-100 | Very Strong | 💚 Neon Green | Centuries |

**File:** `Task-03/password_strength_checker.html`

---

### Task 04: Keylogger Program ⌨️

> **Objective:** Create a basic keylogger program that records and logs keystrokes. Focus on logging the keys pressed and saving them to a file.

**Features:**
- ⌨️ Real-time keystroke capture & display
- 📝 Timestamped log entries
- 💾 Export logs to `.txt` file
- 🎚️ Adjustable logging modes:
  - All keys
  - Alphanumeric only
  - Special characters only
- 🛑 Start/Pause/Resume/Stop controls
- 🔒 **Educational Use Only** — ethical hacking disclaimer
- ⚠️ Security awareness tips included

**Important Note:**
> ⚠️ This tool is designed for **educational and ethical purposes only**. Keyloggers should only be used on systems you own or have explicit permission to monitor. Unauthorized use is illegal under cybercrime laws.

**File:** `Task-04/keylogger_program.html`

---

## 📸 Screenshots

```
┌─────────────────────────────────────────────────────────────┐
│  🔐 CAESAR CIPHER TERMINAL    │  🖼️ IMAGE ENCRYPTION TOOL   │
│  SKILLCRAFT TECHNOLOGY        │  SKILLCRAFT TECHNOLOGY        │
├───────────────────────────────┼───────────────────────────────┤
│                               │                               │
│     ┌─────────────┐           │     ┌─────────────┐          │
│     │  [PHOTO]    │           │     │  [IMAGE]    │          │
│     │  ◉ Scanning │           │     │  ◉ Encrypted│          │
│     │  ◉ Active   │           │     │  ◉ Preview  │          │
│     └─────────────┘           │     └─────────────┘          │
│                               │                               │
│  [Message Input]              │  [Upload Image]               │
│  [Shift: ===●===] 3          │  [XOR Key: 42]               │
│                               │                               │
│  [🔒 ENCRYPT] [🔓 DECRYPT]  │  [🔒 Encrypt] [🔓 Decrypt]   │
│                               │  [💾 Download]               │
│  Result: KHOOR...             │                               │
│                               │                               │
├───────────────────────────────┼───────────────────────────────┤
│  🔑 PASSWORD CHECKER          │  ⌨️ KEYLOGGER PROGRAM          │
│  SKILLCRAFT TECHNOLOGY        │  SKILLCRAFT TECHNOLOGY        │
├───────────────────────────────┼───────────────────────────────┤
│                               │                               │
│  [Enter Password...]          │  [Start Logging] [Stop]        │
│                               │                               │
│  Strength: ████████░░ STRONG │  Log Output:                  │
│                               │  [2026-07-24 10:30:15] H      │
│  ✅ 12+ chars                 │  [2026-07-24 10:30:16] E      │
│  ✅ Uppercase                 │  [2026-07-24 10:30:16] L      │
│  ✅ Lowercase                 │  [2026-07-24 10:30:17] L      │
│  ✅ Numbers                   │  [2026-07-24 10:30:17] O      │
│  ✅ Special chars             │                               │
│  ⏱️ Crack time: 200 years     │  [💾 Save Log]               │
│                               │                               │
└─────────────────────────────────────────────────────────────┘
```

---

## 👨‍💻 Author

| | |
|:---|:---|
| **Name** | Intern Developer |
| **Role** | Cyber Security Intern |
| **Organization** | SkillCraft Technology |
| **Program** | Internship 2026 |
| **Track Code** | CS |
| **Intern ID** | SKL-2026-INT-001 |

---

## 🙏 Acknowledgements

- **SkillCraft Technology** for providing this internship opportunity
- **Julius Caesar** for the Caesar Cipher (c. 100 BC)
- **The Matrix** film for visual inspiration
- **Cyberpunk genre** for the aesthetic direction

---

## 📜 License

This repository is created for **educational purposes** under the SkillCraft Technology Cybersecurity Internship Program 2026.

```
┌─────────────────────────────────────────────┐
│  SKILLCRAFT TECHNOLOGY                     │
│  CYBERSECURITY INTERNSHIP 2026             │
│  TRACK CODE: CS                            │
│  ALL TASKS COMPLETED ✅                     │
└─────────────────────────────────────────────┘
```

---

<p align="center">
  <strong>Built with 💚 for SkillCraft Technology</strong><br>
  <sub>Cryptography • Web Security • Ethical Hacking • Cyber Defense</sub>
</p>
