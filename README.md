# 🔐 Python Secret Message Encoder & Decoder (Caesar Cipher)

A lightweight, beginner-friendly Python command-line tool that encrypts and decrypts text messages using the **Caesar Cipher** substitution technique. Built to explore foundational cryptography, character encoding, and secure data transformation in Python.

---

## ✨ Features
• **Encode Secret Messages:** Shifts alphabetical characters forward by a custom key to obscure plaintext.
• **Decode Secret Messages:** Reverses the shift to restore the original message.
• **Custom Shift Key:** Supports any shift value from `0` to `25`.
• **Case & Symbol Preservation:** Maintains uppercase/lowercase formatting while leaving spaces, numbers, and punctuation intact.
• **Zero External Dependencies:** Built using standard Python libraries—runs smoothly on desktop or mobile IDEs (like Pydroid 3).

---

## 🛠️ Concepts Practiced

• **Cryptography Fundamentals:** Symmetric substitution ciphers and basic encryption/decryption logic.
• **ASCII Manipulation:** Using Python's built-in `ord()` and `chr()` functions.
• **Modular Arithmetic:** Wrapping alphabet shifts cleanly using `% 26`.
• **Control Flow & Functions:** Writing modular, reusable Python functions (`encode_message` and `decode_message`).

---

## 🚀 How to Run

1. **Clone or download** this repository:
   ```bash
   git clone https://github.com
   cd python-caesar-cipher
   ```

2. **Run the Python script:**
   ```bash
   python caesar_cipher.py
   ```

---

## 💻 Example Usage

```text
Enter your secret message: HELLO WORLD!
Enter the shift number (0-25): 3
Type E to Encode or D to Decode: E
Encoded Message: KHOOR ZRUOG!
```

```text
Enter your secret message: KHOOR ZRUOG!
Enter the shift number (0-25): 3
Type E to Encode or D to Decode: D
Decoded Message: HELLO WORLD!
```

---

## 👩‍💻 Author
**Haripriya M**  
1st Year B.Tech IT Student | Sona College of Technology  
*Aspiring Cloud Security Engineer*

