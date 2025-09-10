# Handwriting Text Generator

This is a simple Python project that converts any text into a **handwriting-style image**. You can write anything you like, and the program will generate a PNG file that looks like it was handwritten.

---

## How It Works

- You type the text you want to convert.
- The program uses a **cursive/handwriting font** to draw the text on an image.
- The final image is saved as `handwriting.png` in the same folder.

---

## Features

- Converts text into a realistic handwriting style.
- Supports custom text and colors.
- Saves output as a PNG file.
- Works offline — no internet required.

---

## Requirements

- Python 3.x
- Pillow library (install with `pip install pillow`)
- Handwriting-style TTF font (like Brush Script, Segoe Script, or any cursive font)

---

## How to Use

1. Make sure Python and Pillow are installed.
2. Place your `.ttf` font in a known folder or use a system font.
3. Edit the text in the Python file: 
   txt = "Your text here"
   
4. Run the script:
   python handwriting_generator.py   
5. Check the same folder for handwriting.png.

Example

Input text:

Hi, my name is Nitish Shakya. I am a boy.


Output:
<img width="790" height="374" alt="image" src="https://github.com/user-attachments/assets/e8ae4575-e34d-4428-b083-d4a47ef522c5" />


vbnet
Copy code
