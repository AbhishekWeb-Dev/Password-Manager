# 🔐 Password-Manager

![Python](https://img.shields.io/badge/Python-3.6%2B-blue)
![Interface](https://img.shields.io/badge/Interface-CLI-green)

A lightweight command-line password manager built with Python. Save, view and generate passwords from a simple text menu.

## 📑 Table of Contents

- [Features](#-features)
- [Prerequisites](#-prerequisites)
- [How to Run](#-how-to-run)
- [Usage](#-usage)
- [Project Structure](#-project-structure)
- [Troubleshooting](#-troubleshooting)
- [Security Notice](#-security-notice)
- [Future Improvements](#-future-improvements)
- [Contributing](#-contributing)

## ✨ Features

- Save passwords by website name
- View all saved passwords
- Generate random 8-character passwords
- Store data locally in a text file

## 📋 Prerequisites

- [Python 3.6+](https://www.python.org/downloads/) (on Windows, tick **Add Python to PATH** during installation)
- [Git](https://git-scm.com/downloads) (optional)

No external libraries are required.

## 🚀 How to Run

**1. Check that Python is installed**

```bash
python --version
```

**2. Download the project**

```bash
git clone https://github.com/<your-username>/Password-Manager.git
```

Without Git, click **Code → Download ZIP** on GitHub and extract it.

**3. Open the project folder**

```bash
cd Password-Manager
```

For a ZIP download, the folder may be named `Password-Manager-main`.

**4. Run the program**

```bash
python main.py
```

On macOS or Linux, use `python3` in place of `python`.

## 💻 Usage

```
----PERSONAL PASSWORD MANAGER----
1. Save Password
2. View Password
3. Generate Password
4. Exit
```

| Option | Action |
|--------|--------|
| 1 | Enter a website and password to save them |
| 2 | List all saved passwords |
| 3 | Display a new random password (not saved automatically) |
| 4 | Exit the program |

## 📁 Project Structure

```
Password-Manager/
├── main.py          # Application code
├── passwords.txt    # Created on first save
├── .gitignore       # Keeps passwords.txt out of Git
└── README.md        # Documentation
```

## 🛠 Troubleshooting

| Problem | Solution |
|---------|----------|
| `python` is not recognized | Try `py` on Windows or `python3` on macOS/Linux |
| `No such file or directory` | Make sure you are inside the project folder |
| Saved passwords are missing | Run the program from the same folder each time |

## ⚠️ Security Notice

This project is for learning purposes. Passwords are **stored in plain text**, so do not use it for real accounts. Never commit `passwords.txt`.

Enter website names without `:` (for example, `example.com`).

## 🔮 Future Improvements

- Encryption and a master password
- Stronger generation using the `secrets` module
- Search, update and delete options

## 🤝 Contributing

Contributions are welcome. Fork the repository, create a branch, commit your changes and open a pull request.
