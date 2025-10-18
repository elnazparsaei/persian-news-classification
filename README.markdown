# ChatGui

A simple GUI application for text classification in Persian using `hazm`, `nltk`, and `tkinter`.

## Features
- Input Persian text via a GUI.
- Tokenize and stem text using `hazm`.
- Predict text class using a pre-trained SVM model.

## Requirements
- Python 3.11
- Libraries: `nltk`, `hazm`, `scikit-learn`, `tkinter`

## Installation
1. Clone the repository:
   ```bash
   git clone https://github.com/elnazparsaei/persian-news-classification
   cd persian-news-classification
   ```
2. Install dependencies:
   ```bash
   pip install nltk hazm scikit-learn
   sudo apt install python3-tk  # On Linux
   ```
   For Windows, `tkinter` is included with Python, but ensure it's installed.
3. Download NLTK data:
   ```python
   import nltk
   nltk.download('stopwords')
   ```

## Usage
### Running the Python Script
1. Ensure the `models` folder (containing `myvectz.ep`, `myle.ep`, `mysvmc.ep`, `stopwords.txt`) is in the project directory.
2. Run the script:
   ```bash
   python ChatGui.py
   ```
3. Enter Persian text in the input box and click "ارسال" to see the predicted class.

### Running the Executable (Linux)
1. Ensure the `models` folder is in the same directory as the executable.
2. Run the executable:
   ```bash
   chmod +x ChatGui
   ./ChatGui
   ```

### Note for Windows Users
- The provided executable is for Linux. To run on Windows:
  1. Use the Python script method above (recommended).
  2. Alternatively, create a Windows executable using PyInstaller on a Windows machine:
     ```bash
     pip install pyinstaller
     pyinstaller --onefile --windowed --add-data "models;models" ChatGui.py
     ```
     Run the generated `dist\ChatGui.exe`.
  - Ensure `models` folder is in the same directory as `ChatGui.exe`.


