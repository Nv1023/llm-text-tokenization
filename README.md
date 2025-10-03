# 📝 LLM Text Tokenization

![Python](https://img.shields.io/badge/Python-3.9-blue?logo=python)
![Status](https://img.shields.io/badge/Status-Active-brightgreen)
![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)
![Contributions](https://img.shields.io/badge/Contributions-Welcome-orange)

A lightweight implementation of **modern text tokenization techniques** (BPE, WordPiece, Unigram) used in **Large Language Models (LLMs)**.  
This project demonstrates how raw text is broken down into tokens — a fundamental step in training and using language models.

---

Enter your text, select a model, and see how it is tokenized!

![](tokenization-screenshot.png)

---

## 🌟 Features
- ✂️ **Byte Pair Encoding (BPE)** – merges frequent character pairs.
- 🧩 **WordPiece Tokenization** – subword-based, used in BERT.
- 📖 **Unigram Language Model** – probabilistic tokenization approach.
- ⚡ **Custom Tokenizer** – build your own rules.
- 🛠 **Easy to extend** – experiment with your own tokenization logic.

---

## 📂 Project Structure
llm-text-tokenization/
│── src/ # Tokenizer implementation files
│── notebooks/ # Jupyter notebooks with examples
│── requirements.txt # Dependencies
│── README.md # Project documentation
│── LICENSE # Open-source license

yaml
Copy code

---

## 🛠 Tech Stack
- **Language**: Python  
- **Libraries**: NumPy, Pandas, NLTK / HuggingFace Tokenizers (if used)  
- **Tools**: Jupyter Notebook, Matplotlib/Seaborn (for visualization)

---

## 🚀 Installation & Usage

### 1. Clone the Repository
```bash
git clone https://github.com/Nv1023/llm-text-tokenization.git
cd llm-text-tokenization
2. Create Virtual Environment (optional but recommended)
bash
Copy code
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate
3. Install Dependencies
bash
Copy code
pip install -r requirements.txt
4. Run Example Notebook
bash
Copy code
jupyter notebook notebooks/demo.ipynb
📊 Example
Input text:

arduino
Copy code
"Tokenization is the first step in building LLMs."
BPE Tokenizer output:

css
Copy code
['Token', 'ization', ' is', ' the', ' first', ' step', ' in', ' building', ' LL', 'Ms', '.']
WordPiece output:

css
Copy code
['Token', '##ization', 'is', 'the', 'first', 'step', 'in', 'building', 'LLM', '##s', '.']
🎯 Applications
Preprocessing pipeline for NLP & LLM training

Understanding subword tokenization techniques

Educational project to explain tokenization

Extendable for custom language models

🤝 Contributing
Contributions are welcome!

Fork the repo 🍴

Create a new branch 🌱

Submit a PR 🔥

📜 License
This project is licensed under the MIT License – see the LICENSE file for details.

👨‍💻 Author
Nagavengadeshwaran S
📧 Email: 24f1000802@ds.study.iitm.ac.in
🔗 GitHub: Nv1023

