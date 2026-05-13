# Family Expense Tracker

A Python-based expense tracking application built with Streamlit that helps families manage and monitor their expenses efficiently.

## Features

- Track family expenses by category
- Monitor earnings for family members
- Visualize spending patterns with charts
- Manage multiple family members
- Simple and intuitive web interface

## Requirements

- **Python 3.11** (required)
- Streamlit
- Matplotlib
- streamlit-option-menu

## Installation

1. Clone or download this project
2. Navigate to the project directory:
   ```bash
   cd Expense-Tracker
   ```

3. Create a virtual environment (Python 3.11):
   ```bash
   python3.11 -m venv .venv
   ```

4. Activate the virtual environment:
   ```bash
   # On macOS/Linux:
   source .venv/bin/activate
   
   # On Windows:
   .venv\Scripts\activate
   ```

5. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```

## Usage

Run the application with:
```bash
streamlit run app.py
```

The app will open in your default web browser at `http://localhost:8501`

## Project Structure

```
Expense-Tracker/
├── app.py              # Main Streamlit application
├── main.py             # Core logic and classes
├── requirements.txt    # Project dependencies
├── README.md           # This file
├── assets/             # Images and logos
└── styles/             # CSS styling
```

## Author

Created for Grade 12 Project
