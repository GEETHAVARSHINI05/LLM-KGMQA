# LLM-KGMQA Medical Intelligence System

## Overview
This is a Flask-based multilingual medical query analysis system.
It identifies diseases from user queries and provides:
- Disease match
- Department
- ICD-10 Code
- SNOMED CT ID
- Generated medical answer
- Recommended treatments
- Risk factors
- Entity linking
- Reasoning path
- Evaluation metrics

## Supported Languages
- English
- Hindi
- French
- Spanish
- German
- Tamil
- Kannada
- Malayalam
- Arabic
- Portuguese

## Datasets Used
- medical_data.csv
- ICD-10 code mapping
- SNOMED CT concept mapping

## Installation
pip install -r requirements.txt
python app.py

## Run
Open browser:
http://127.0.0.1:5000/input