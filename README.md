# FAQ Chatbot using TF-IDF and Cosine Similarity

## Overview

This project is a simple FAQ (Frequently Asked Questions) chatbot developed in Python. It uses Natural Language Processing (NLP) techniques to identify the most relevant answer to a user's query. Instead of relying on exact keyword matching, the chatbot converts questions into numerical vectors using the **TF-IDF (Term Frequency–Inverse Document Frequency)** algorithm and compares them using **Cosine Similarity** to find the closest matching FAQ.

The chatbot runs in a command-line interface where users can ask questions and receive predefined responses based on semantic similarity.

---

## Features

* Interactive command-line chatbot.
* Uses Natural Language Processing (NLP) for question matching.
* Implements **TF-IDF Vectorization** for text representation.
* Uses **Cosine Similarity** to measure similarity between user queries and stored FAQs.
* Returns the most relevant answer instead of relying on exact text matching.
* Handles unknown questions gracefully by displaying an appropriate message.
* Simple, lightweight, and easy to extend with additional FAQs.

---

## Technologies Used

* Python 3
* Scikit-learn

  * `TfidfVectorizer`
  * `CosineSimilarity`

---

## Project Structure

```
FAQ-Chatbot/
│
├── chatbot.py        # Main chatbot program
└── README.md         # Project documentation
```

---

## How It Works

1. A collection of predefined FAQ questions and answers is stored in a Python dictionary.
2. The FAQ questions are converted into numerical vectors using **TF-IDF Vectorizer**.
3. The user enters a question through the terminal.
4. The user's question is transformed into a TF-IDF vector.
5. Cosine Similarity compares the user's question with all stored FAQ questions.
6. The chatbot selects the question with the highest similarity score.
7. If the similarity score is greater than **0.2**, the corresponding answer is displayed.
8. Otherwise, the chatbot responds:

```
Sorry, I couldn't find a relevant answer.
```

---

## Sample FAQs

| Question                  | Answer                                        |
| ------------------------- | --------------------------------------------- |
| What is Python?           | Python is a popular programming language.     |
| What is AI?               | AI stands for Artificial Intelligence.        |
| What is Machine Learning? | Machine Learning is a branch of AI.           |
| What is NLP?              | NLP stands for Natural Language Processing.   |
| Who developed Python?     | Python was developed by Guido van Rossum.     |
| What is ChatGPT?          | ChatGPT is an AI chatbot developed by OpenAI. |

---

## Installation

### Clone the repository

```bash
git clone https://github.com/your-username/faq-chatbot.git
cd faq-chatbot
```

### Install dependencies

```bash
pip install scikit-learn
```

---

## Running the Chatbot

Run the Python script:

```bash
python chatbot.py
```

Example:

```
===== FAQ Chatbot =====
Type 'exit' to quit.

You: What is AI?
Bot: AI stands for Artificial Intelligence.

You: Who made Python?
Bot: Python was developed by Guido van Rossum.

You: exit
Bot: Goodbye!
```

---

## Future Enhancements

* Add a larger FAQ database.
* Store FAQs in a JSON or database instead of hardcoding them.
* Build a graphical user interface (GUI).
* Develop a web application using Flask or Django.
* Integrate speech-to-text and text-to-speech features.
* Support multiple languages using translation APIs.
* Improve semantic matching using transformer-based language models such as Sentence Transformers or BERT.

---

## Applications

This chatbot can be adapted for:

* College help desks
* Company FAQs
* Customer support
* E-commerce websites
* Educational platforms
* Healthcare information systems

---

## Conclusion

This project demonstrates how Natural Language Processing techniques can be used to build an intelligent FAQ chatbot. By leveraging TF-IDF vectorization and Cosine Similarity, the chatbot can understand user queries based on textual similarity and provide the most relevant predefined response. It serves as an excellent beginner-friendly project for learning the fundamentals of NLP, information retrieval, and chatbot development in Python.
