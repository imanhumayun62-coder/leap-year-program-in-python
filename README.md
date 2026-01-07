# 🌟 Advanced Leap Year Checker (Python)

A clean, professional, and **teacher‑impressing** Python program that checks whether a given year is a **leap year** using correct logic, functions, and proper input validation.

---

## 📌 Project Overview

This program determines whether a year is a leap year based on the official Gregorian calendar rules. It is designed not just to work, but to demonstrate **good programming practices** expected from a serious Python learner.

---

## ✨ Features

* ✅ Accurate leap year calculation
* 🧠 Uses **functions** for clean logic separation
* 🛡️ Handles invalid input using **exception handling**
* 📖 Includes comments and docstrings for clarity
* 🎯 User‑friendly and well‑formatted output

---

## 🧮 Leap Year Rules Used

A year is considered a **leap year** if:

* It is divisible by **400**, OR
* It is divisible by **4** but **not divisible by 100**

---

## 🖥️ Sample Output

```
===================================
      🌟 LEAP YEAR CHECKER 🌟      
===================================
Enter a year (e.g. 2024): 2024
✅ 2024 is a LEAP YEAR 🎉
===================================
```

---

## 🛠️ Requirements

* Python 3.x
* Basic understanding of Python input/output

---

## 🚀 How to Run the Program

1️⃣ Save the file as `leap_year.py`

2️⃣ Open terminal or command prompt

3️⃣ Run the program:

```bash
python leap_year.py
```

---

## 📂 Project Structure

```
Leap-Year-Checker/
│
├── leap_year.py   # Python source code
└── README.md      # Documentation
```

---

## 🧪 Source Code

```python
def is_leap_year(year):
    """
    This function checks whether a given year is a leap year or not.
    Returns True if leap year, otherwise False.
    """
    if (year % 400 == 0) or (year % 4 == 0 and year % 100 != 0):
        return True
    return False


print("===================================")
print("      🌟 LEAP YEAR CHECKER 🌟      ")
print("===================================")

try:
    year = int(input("Enter a year (e.g. 2024): "))

    if year <= 0:
        print("❌ Please enter a valid positive year.")
    else:
        if is_leap_year(year):
            print(f"✅ {year} is a LEAP YEAR 🎉")
        else:
            print(f"❌ {year} is NOT a leap year.")

except ValueError:
    print("❌ Invalid input! Please enter numbers only.")

print("===================================")
```

---

## 🎓 Learning Outcomes

* Understanding **functions** in Python
* Applying **conditional logic** effectively
* Using **exception handling** (`try-except`)
* Writing readable and maintainable code
* Improving presentation and documentation skills

---

## 📜 License

This project is free to use for **educational and learning purposes**.

---

### ⭐ Tip for Students

> Presenting clean code with good documentation makes a **huge difference** — even for simple programs.

Happy Coding! 🚀🐍
