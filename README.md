📌 Project Title: Automated MCQ Generation using NLP
📖 Project Overview

This project automatically generates Multiple Choice Questions (MCQs) from input text using Natural Language Processing (NLP) techniques. It extracts key concepts, forms questions, and generates distractors (incorrect but meaningful options).

🔧 Technologies Used

Python

NLP Libraries: spaCy, NLTK, Transformers

Machine Learning / Deep Learning Models

Optional: Flask/Streamlit (if UI implemented)

🗂 Main Features

Text Input (paragraph/chapter)

Keyword Extraction

Question Formation

Distractor Generation

Final Output as MCQs with options & correct answer

📂 Folder Structure
NLP-MCQ-Generation/
│-- main.py
│-- requirements.txt
│-- README.md
│-- /data
│-- /models
│-- /output

▶️ How to Run
pip install -r requirements.txt
python main.py


(Main script reads input text and generates MCQs in the output folder.)

✅ Sample Output

Question: Who discovered gravity?
a) Newton
b) Einstein
c) Galileo
d) Edison
Answer: Newton

🎯 Objective

To reduce manual effort in question creation and enhance e-learning automation.

📄 Requirements.txt (Exact Libraries Example)
spacy
nltk
transformers
torch
pandas
numpy
flask   # only if you have UI
