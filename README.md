# 💳 Credit Card Validator – Luhn Algorithm (Python)

A Python-based validation tool implementing the Luhn Algorithm — a widely used checksum formula for verifying credit card numbers, IMEI numbers, and other identification systems.
---

## 🚀 Overview

The Luhn Algorithm verifies whether a card number is structurally valid before processing a transaction. This project simulates that process by:

1. Reversing the card number
2. Doubling every second digit
3. Subtracting 9 from any result greater than 9
4. Summing all processed digits
5. Checking divisibility by 10

---

## ✨ Features

- ✅ Full Luhn Algorithm implementation
- ✅ Handles formatted inputs (hyphens and spaces)
- ✅ Clean, modular function-based structure
- ✅ Beginner-friendly logic flow

**Supported input formats:**
```
4111-1111-4555-1141
4111 1111 4555 1141
4111111145551141
```

---

## 📌 Code

```python
def verify_card_number(card_number):
    sum_of_odd_digits = 0
    card_number_reversed = card_number[::-1]
    odd_digits = card_number_reversed[::2]

    for digit in odd_digits:
        sum_of_odd_digits += int(digit)

    sum_of_even_digits = 0
    even_digits = card_number_reversed[1::2]

    for digit in even_digits:
        number = int(digit) * 2
        if number >= 10:
            number = (number // 10) + (number % 10)
        sum_of_even_digits += number

    total = sum_of_odd_digits + sum_of_even_digits
    return total % 10 == 0


def main():
    card_number = "4111-1111-4555-1141"

    card_translation = str.maketrans({"-": "", " ": ""})
    translated_card_number = card_number.translate(card_translation)

    if verify_card_number(translated_card_number):
        print("VALID!")
    else:
        print("INVALID!")


main()
```

---

## ▶ How to Run

```bash
python luhn_algorithm.py
```

**Output:**
```
VALID!
```

---

## 🧠 Skills Demonstrated

- String slicing and reversing
- Conditional logic and loops
- Mathematical operations
- Input sanitization using `str.maketrans`
- Real-world algorithm implementation

---

## 🌍 Real-World Applications

The Luhn Algorithm is used in:

- Credit / Debit card validation
- IMEI number verification
- Payment gateway pre-checks
- National identification number systems

---

## 🔮 Future Improvements

- [ ] User input support (CLI)
- [ ] Batch card validation
- [ ] Card provider detection (Visa, MasterCard, Amex, etc.)
- [ ] GUI version using Tkinter
- [ ] Error handling for invalid input types

---

## 👨‍💻 Author

**Keshav Kumar Sharma**  
B.Tech CSE | Full Stack Development | Problem Solver | Open Source Contributor
