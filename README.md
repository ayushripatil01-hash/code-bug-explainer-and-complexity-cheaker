# code-bug-explainer-and-complexity-cheaker
An AI-powered web tool built with Python, Streamlit, and the Google Gemini API that explains code bugs in simple terms and analyzes Big-O time and space complexity.
# Code Bug Explainer & Complexity Checker

An AI-powered developer assistant built with **Python**, **Streamlit**, and the **Google Gemini API**. It helps students and developers quickly find errors in their code, understand why they happen in plain English, and evaluate algorithm efficiency.

## Key Features
* **Bug Detection & Explanation:** Identifies syntax and logical errors and explains how to fix them clearly.
* **Big-O Complexity Analysis:** Evaluates the **Time Complexity** and **Space Complexity** of the submitted code.
* **Interactive Web Interface:** Clean, easy-to-use UI built with Streamlit where users can paste or upload code snippets.

## Tech Stack
* **Language:** Python
* **Frontend / UI:** Streamlit
* **AI Engine:** Google Gemini API (`google-genai`)

## How to Run Locally
1. Clone or download this repository.
2. Install the required libraries:
   ```bash
   pip install streamlit google-genai
   ```
3. Run the Streamlit app:
   ```bash
   python -m streamlit run app.py
   ```
4. Enter your Google Gemini API key in the app and paste your code to analyze it.
