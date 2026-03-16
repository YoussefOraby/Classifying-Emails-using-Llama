# Email Classification using Llama

This project builds an email classification system using a local Llama model.

The system reads emails and classifies them into three categories:

- Priority
- Updates
- Promotions

## Technologies
- Python
- llama-cpp-python
- Llama Local LLM

## Dataset
data/email_categories_data.csv

## How it works
1. Load Llama model from model.gguf
2. Use few-shot prompt examples
3. Classify email content
