# Ascii185 — Custom Encryption System  
Created by **Vot•Dot**

Ascii185 v4 is a reversible, experimental encryption system built for fun, learning, and chaos.  
It combines multiple transformation layers to create a unique cipher that is both cursed and fully reversible.

---

## Features

- FS metadata blocks  
- ROT47 metadata encoding  
- SUB sanitization for control characters  
- XOR scrambling  
- Unicode shifting  
- Index‑based distortion  
- Vowel shifting  
- Full punctuation restoration  
- Infinite self‑encrypting capability  

Ascii185 v4 is designed so that its own output can be encrypted again and again without breaking the structure.

---

## How It Works

1. Extract punctuation + control chars  
2. Store them in a metadata block  
3. Reverse the string  
4. Shift vowels  
5. Sanitize control chars  
6. Apply Unicode shifting  
7. XOR with key  
8. Add index offset  
9. Add global Unicode offset  
10. ROT47‑encode metadata  
11. Wrap metadata in FS separators  
12. Output final encrypted string  

Decryption reverses every step perfectly.

---

## License

This project is licensed under the MIT License.  
You are free to use, modify, and distribute it as long as you include the license and credit **Vot•Dot**.

---

## Author

**Vot•Dot**  
Creator of Ascii185  
Cipher engineer, chaos enjoyer, Unicode manipulator
