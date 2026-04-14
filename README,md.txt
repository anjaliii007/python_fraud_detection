# Python Fraud Detection System

## Overview
This project is a simple real-life inspired Python application based on the use of Python in the finance industry for fraud detection.

Banks and digital payment companies use Python to analyze transactions and detect suspicious activity. This mini project demonstrates that idea using rule-based logic.

## Features
- Reads transaction data from a CSV file
- Checks for suspicious and fraudulent transactions
- Displays transaction status as Normal, Suspicious, or Fraudulent

## Technologies Used
- Python
- CSV module

## Fraud Detection Rules
- If transaction amount is greater than 100000 and location is different from usual location, it is marked as Fraudulent.
- If transaction amount is greater than 50000 or more than 5 transactions happen within 1 hour, it is marked as Suspicious.
- Otherwise, it is marked as Normal.

## Real-Life Industry Use
In the banking and fintech industry, Python is used for fraud detection by analyzing transaction patterns, customer behavior, and unusual activities. This helps companies reduce fraud, protect customers, and improve security.

## How to Run
1. Make sure Python is installed.
2. Keep `fraud_detection.py` and `transactions.csv` in the same folder.
3. Run the following command:

```bash
python fraud_detection.py