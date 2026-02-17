# Python BMI Calculator

![Python](https://img.shields.io/badge/Python-3.x-blue?style=for-the-badge&logo=python&logoColor=white)
![License](https://img.shields.io/badge/License-MIT-green?style=for-the-badge)
![Status](https://img.shields.io/badge/Status-Active-brightgreen?style=for-the-badge)

A simple yet effective **Body Mass Index (BMI) Calculator** built with Python. Enter your weight and height to instantly get your BMI value along with a health classification and risk level.

---

## 📋 Table of Contents

- [About](#about)
- [BMI Formula](#bmi-formula)
- [BMI Classification](#bmi-classification)
- [Features](#features)
- [Getting Started](#getting-started)
- [Usage](#usage)
- [Example Output](#example-output)
- [License](#license)

---

## 📌 About

This project is a beginner-friendly Python script that calculates the Body Mass Index (BMI) based on **weight** and **height**. BMI is a widely used screening tool to categorize body weight relative to height and assess potential health risks.

---

## 📐 BMI Formula
```
BMI = Weight (kg) / Height (m)²
```

| System   | Formula                                              |
|----------|------------------------------------------------------|
| Metric   | Weight (kg) / Height (m) × Height (m)                |
| Imperial | Weight (lbs) × 703 / Height (in) × Height (in)       |

> This project currently implements the **Metric system**.

---

## 📊 BMI Classification

| BMI Range     | Category         | Health Risk     |
|---------------|------------------|-----------------|
| Below 18.5    | Underweight      | Minimal         |
| 18.5 – 24.9   | Normal Weight    | Minimal         |
| 25.0 – 29.9   | Overweight       | Increased       |
| 30.0 – 34.9   | Obese            | High            |
| 35.0 – 39.9   | Severely Obese   | Very High       |
| 40.0 and over | Morbidly Obese   | Extremely High  |

---

## ✨ Features

- ✅ Calculates BMI using the standard metric formula  
- ✅ Classifies BMI into 6 health categories  
- ✅ Displays associated health risk level  
- ✅ Validates input — handles zero or negative values  
- ✅ Lightweight — no external libraries required  

---

## 🚀 Getting Started

### Prerequisites

Python 3.x installed on your machine. Download from [python.org](https://www.python.org/downloads/).

### Installation

1. **Clone the repository:**
```bash
   git clone https://github.com/your-username/Python_Project_BMI_Calculator.git
```

2. **Navigate to the project directory:**
```bash
   cd Python_Project_BMI_Calculator
```

3. **Run the script:**
```bash
   python bmi_calculator.py
```

---

## 🖥️ Usage

When you run the script, you'll be prompted to enter:

1. Your **weight** in kilograms (kg)  
2. Your **height** in meters (m)

The program will then display:
- Your **BMI value** (rounded to 2 decimal places)
- Your **BMI category** (e.g., Normal Weight, Overweight)
- Your **health risk level** (e.g., Minimal, High, Extremely High)

---

## 💡 Example Output
```
Enter Weight (kg): 70
Enter Height (m): 1.75
22.86
Normal Weight Minimal
```
```
Enter Weight (kg): 95
Enter Height (m): 1.70
32.87
Obese High
```
```
Enter Weight (kg): -5
Enter Height (m): 1.70
Invalid Input
```

---

## 📁 Project Structure
```
Python_Project_BMI_Calculator/
│
├── bmi_calculator.py    # Main Python script
└── README.md            # Project documentation
```

---

## 📄 Source Code
```python
# Input
weight = float(input("Enter Weight (kg): "))
height = float(input("Enter Height (m): "))
bmi = weight / height ** 2
print(f"{bmi:.2f}")

# Conditions
if weight <= 0 or height <= 0:
    print("Invalid Input")
elif bmi < 18.5:
    print("Underweight    Minimal")
elif bmi <= 24.9:
    print("Normal Weight  Minimal")
elif bmi <= 29.9:
    print("Overweight     Increased")
elif bmi <= 34.9:
    print("Obese          High")
elif bmi <= 39.9:
    print("Severely Obese Very High")
else:
    print("Morbidly Obese Extremely High")
```

---

## 📜 License

This project is licensed under the **MIT License** — feel free to use, modify, and distribute it.

---

## 🙌 Contributing

Contributions are welcome! If you'd like to improve this project (e.g., add Imperial support, a GUI, or unit tests), feel free to fork the repo and submit a pull request.

---

> *Built with ❤️ using Python*
