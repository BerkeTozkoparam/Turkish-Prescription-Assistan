# Offline Turkish Prescription Assistant (LLM Integrated)

## Project Overview
This project is a completely **free and offline** Turkish prescription assistant.  
It analyzes prescriptions entered by the user and displays drug descriptions along with morning/noon/evening schedules in a weekly table.  
Additionally, it can generate predictions about the drugs in the prescription using an **offline LLM**.  

> ⚠️ This project is **for educational purposes only** and is not a substitute for medical advice.  
> Always consult a healthcare professional for real treatments or drug usage.

---

## Features
- Matches prescriptions with a 100-drug Turkish dictionary  
- Weekly table: Monday – Sunday, morning/noon/evening usage  
- Offline LLM integration (PT4All / Vicuna / distilgpt2, etc.)  
- User-friendly Gradio interface  
- Stores prescription history and updates the table  

---

## Installation
1. Python 3.10 or higher is recommended  
2. Install the required libraries:

```bash
pip install gradio transformers pandas
