# 💳 ATM Banking System (C# Console Application)

## 📌 Overview

This project is a **console-based ATM Banking System** developed in C#.
It simulates real-world ATM operations such as balance checking, withdrawals, deposits, fast cash, and transaction history.

The goal of this project is to practice **problem-solving, logic building, and core programming concepts** in C#.

---

## 🚀 Features

* 🔐 PIN Authentication (3 Attempts Limit)
* 💰 Balance Inquiry
* 💸 Withdraw Money (with daily limit)
* 💵 Deposit Money
* ⚡ Fast Cash Options
* 📜 Transaction History Tracking
* 🔒 Account Lock after multiple failed attempts

---

## 🛠️ Technologies Used

* C# (.NET Console Application)
* System Collections (List)
* Control Structures (Loops, Switch Case)

---

## 📂 Project Structure

* `Program.cs` → Main ATM logic
* Uses `List<string>` to store transaction history

---

## ⚙️ How It Works

1. User enters ATM PIN
2. System validates PIN (max 3 attempts)
3. After successful login, user selects options:

   * Check Balance
   * Withdraw Money
   * Deposit Money
   * Fast Cash
   * View Transaction History
4. System updates balance and stores transactions

---

## 🔒 Security Features

* Maximum 3 incorrect PIN attempts
* Daily withdrawal limit (50,000)
* Cannot withdraw more than available balance

---

## 📸 Sample Output

```
==========ATM MACHINE==========
ENTER THE ATM PIN

Welcome To The ATM Successfully

1: CHECK BALANCE
2: Withdraw Amount
3: Deposit Amount
4: Fast Cash
5: Transaction History
6: Exit
```

---

## ⚠️ Limitations

* No database (data resets when program restarts)
* No multiple user support (single account only)
* No input validation (may crash on invalid input)

---

## 🔥 Future Improvements

* 👥 Multiple User Accounts
* 💸 Money Transfer Feature
* 🗂️ File Handling (Save Data)
* ✅ Input Validation using `TryParse`
* 🧱 Code Refactoring using Functions & OOP

---

## 🧠 Learning Outcomes

* C# fundamentals
* Loops and conditional logic
* List data structure
* Real-world problem simulation

---

## 👨‍💻 Author

Developed by **Rao Abdullah**

---

## ⭐ Support

If you like this project:

* ⭐ Star the repository
* 🍴 Fork it
* 🛠️ Improve it

---
