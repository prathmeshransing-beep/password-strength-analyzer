# 🔐 Password Strength Analyzer

A modern, interactive web-based **Password Strength Analyzer** that evaluates password security in real-time and provides suggestions for improvement. It also generates strong password alternatives and keeps a temporary history for better usability.

---

## 🚀 Features

* ✅ Real-time password strength analysis
* 📊 Visual strength indicator (progress bar + labels)
* 🔍 Detailed validation checks:

  * Minimum 8 characters
  * 12+ characters (recommended)
  * Uppercase & lowercase letters
  * Numbers
  * Special characters
  * No repeated sequences
  * Not a common password pattern
* 💡 Smart suggestions to improve weak passwords
* 🔐 Strong password generator
* 📋 Copy-to-clipboard functionality
* ⚠️ Password reuse warning
* 🕘 Session-based password history (max 10 entries)
* 🌙 Light/Dark mode support

---

## 🖥️ Demo

Simply open the `index.html` file in your browser to use the application.

---

## 📂 Project Structure

```
Password-Strength-Analyzer/
│
├── index.html     # Main application file (HTML, CSS, JS)
└── README.md      # Project documentation
```

---

## ⚙️ How It Works

The application evaluates password strength based on:

* Length of the password
* Character diversity (uppercase, lowercase, numbers, symbols)
* Detection of repeated characters
* Detection of common passwords

A score (0–4) is calculated and displayed as:

| Score | Strength    |
| ----- | ----------- |
| 0     | Very Weak   |
| 1     | Weak        |
| 2     | Fair        |
| 3     | Strong      |
| 4     | Very Strong |

---

## 🛠️ Technologies Used

* HTML5
* CSS3 (Custom properties + responsive design)
* Vanilla JavaScript (No frameworks)

---

## 📌 Usage

1. Enter a password in the input field
2. View:

   * Strength score
   * Visual progress bar
   * Suggestions
3. Click **Generate** to create a strong password
4. Press **Enter** to save password in history
5. Copy generated passwords using the **Copy** button

---

## ⚠️ Note

* Password history is stored **only in the current session** (not saved permanently)
* No data is sent to any server — everything runs locally in the browser

---

## 💡 Future Improvements

* Add backend storage (optional)
* Integrate password breach API (e.g., Have I Been Pwned)
* Add entropy-based scoring
* Export password reports

---

## 🤝 Contributing

Contributions are welcome!

1. Fork the repository
2. Create a new branch
3. Make your changes
4. Submit a pull request

---

## 📜 License

This project is open-source and available under the **MIT License**.

---

## 👨‍💻 Author

**Prathmesh Ashok Ransing**

