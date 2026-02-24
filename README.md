# 🚗 Car Company FAQ Chatbot

A smart FAQ chatbot for a car company built with **TF-IDF similarity matching** and a **Gradio** web interface. Developed as part of **CodeAlpha Task 2**.

---

## 📌 Overview

This chatbot answers common customer questions about cars, pricing, financing, and services using a pre-defined FAQ database. It uses **TF-IDF vectorization** and **cosine similarity** to find the best matching answer for any user query — no large language model or API key required.

---

## ✨ Features

- 20 pre-loaded FAQs covering models, pricing, EVs, financing, warranty, and more
- TF-IDF + cosine similarity for intelligent query matching
- Graceful fallback response for unrecognized questions
- Clean chat interface powered by Gradio
- Shareable public link via `share=True`

---

## 🛠️ Tech Stack

| Component | Technology |
|-----------|------------|
| NLP / Matching | `scikit-learn` (TF-IDF, Cosine Similarity) |
| UI | `gradio` |
| Language | Python 3 |
| Platform | Google Colab |

---

## 🚀 Getting Started

### 1. Clone or open in Colab

Open the notebook directly in [Google Colab](https://colab.research.google.com/drive/1sR6ZrEMWAvls4rXzF0O8BiPYiSqf-b0M).

### 2. Install dependencies

```bash
pip install gradio scikit-learn
```

### 3. Run the notebook

Execute all cells. The Gradio interface will launch with a local and a public shareable link.

---

## 💬 Sample Questions You Can Ask

- *"What car models do you offer?"*
- *"Do you have electric vehicles?"*
- *"What is the warranty period?"*
- *"How do I book a test drive?"*
- *"Do you provide financing?"*
- *"What payment methods do you accept?"*

---

## 🧠 How It Works

1. All FAQ questions are vectorized using **TF-IDF** at startup.
2. When a user submits a question, it is transformed into the same vector space.
3. **Cosine similarity** is computed between the user's query and all FAQ questions.
4. If the best match score exceeds `0.2`, the corresponding answer is returned.
5. Otherwise, a default fallback message is shown.

```
User Input → TF-IDF Transform → Cosine Similarity → Best Match → Answer
```

---

## 📁 Project Structure

```
Task2_AiChatbot.ipynb   # Main notebook (Colab)
README.md               # Project documentation
```

---

## ⚙️ Configuration

You can customize the chatbot by editing the `faqs` dictionary:

```python
faqs = {
    "questions": ["Your question here?", ...],
    "answers":   ["Your answer here.", ...]
}
```

The similarity threshold (default `0.2`) can be adjusted in `CarBot.get_answer()`:

```python
if best_score > 0.2:   # Lower = more lenient, Higher = more strict
```

---

## 📄 License

This project was created for educational purposes as part of the **CodeAlpha Internship Program**.

---

## 🙌 Acknowledgements

- [CodeAlpha](https://www.codealpha.tech/) — Internship Task
- [Gradio](https://gradio.app/) — UI Framework
- [scikit-learn](https://scikit-learn.org/) — ML Utilities
