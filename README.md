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
  * No repeated characters or groups
  * No common words, years or sequences such as `123` or `qwerty`
* 💡 Smart suggestions to improve weak passwords
* 🔐 Strong password generator that uses the browser's cryptographic random numbers
* 📋 Copy-to-clipboard functionality
* ⚠️ Password reuse warning
* 🕘 Session-based password history (max 10 entries)
* 🌙 Light/Dark mode support

---

## 🖥️ Demo

**[Try it in your browser](https://prathmeshransing-beep.github.io/password-strength-analyzer/)**

You can also download `index.html` and open it. It works without an internet connection.

---

## 📂 Project Structure

```
Password-Strength-Analyzer/
│
├── index.html     # Main application file (HTML, CSS, JS)
├── LICENSE        # MIT License
└── README.md      # Project documentation
```

---

## ⚙️ How It Works

The application estimates how many guesses a password would take:

1. It finds the parts an attacker tries first: common words, substitutions such as
   `p@ssw0rd`, years, sequences such as `123` or `qwerty`, and repeated characters or
   groups. Each of these counts as a single character, or as one copy of a repeated group.
2. It multiplies the number of characters left by the bits of randomness in each one,
   which depends on the mix of uppercase, lowercase, numbers and symbols.

| Score | Strength    | Estimated bits |
| ----- | ----------- | -------------- |
| 0     | Very Weak   | Below 28       |
| 1     | Weak        | 28 or more     |
| 2     | Fair        | 40 or more     |
| 3     | Strong      | 60 or more     |
| 4     | Very Strong | 75 or more     |

Passwords shorter than 8 characters are never rated above Weak.

`Password123!` has uppercase, lowercase, a number, a symbol and 12 characters, but it is
rated Very Weak, because it is a common word followed by a common sequence.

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
* The rating is an estimate. The list of common words is short, so a password made of
  other dictionary words, names or personal details can be rated too high

---

## 💡 Future Improvements

* Integrate password breach API (e.g., Have I Been Pwned)
* Recognise more dictionary words and names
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

This project is open-source and available under the [MIT License](LICENSE).

---

## 👨‍💻 Author

**Prathmesh Ashok Ransing**

