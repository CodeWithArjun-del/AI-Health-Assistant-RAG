# 🩺 AI Health Assistant & Diet Recommendation Agent

<p align="center">
  <img src="https://img.shields.io/badge/Python-3.10%2B-blue?logo=python" />
  <img src="https://img.shields.io/badge/Streamlit-Application-red?logo=streamlit" />
  <img src="https://img.shields.io/badge/AI-Generative%20AI-purple" />
  <img src="https://img.shields.io/badge/RAG-Enabled-green" />
  <img src="https://img.shields.io/badge/License-MIT-yellow" />
</p>

### Intelligent Health Assistance Powered by Python, Retrieval-Augmented Generation (RAG), and AI

An AI-powered health assistance application designed to provide context-aware health information and dietary recommendations through an intelligent knowledge-based system.

The project integrates Retrieval-Augmented Generation (RAG) with a nutrition knowledge resource to improve the relevance and contextual accuracy of AI-generated responses.

---

## 🚀 Project Overview

The AI Health Assistant is designed to make health-related information more accessible through an interactive AI-powered system.

By combining Python, Retrieval-Augmented Generation (RAG), and vector-based information retrieval, the application processes relevant knowledge before generating responses.

The project focuses on:

- AI-powered health information assistance.
- Context-aware question answering.
- Nutrition-based information retrieval.
- Personalized dietary recommendation support.
- Knowledge retrieval using vector embeddings.

## ✨ Key Features

- **AI Health Assistance:** Provides conversational assistance for general health-related queries.
- **RAG Integration:** Retrieves relevant information from a knowledge source before generating responses.
- **Diet Recommendations:** Supports dietary suggestions based on user queries and available information.
- **Knowledge-Based Retrieval:** Uses a nutrition PDF as a knowledge resource.
- **Vector Search:** Implements FAISS for efficient similarity-based retrieval.
- **Python Integration:** Uses Python to coordinate application logic and AI components.

## 🛠️ Technology Stack

| Technology | Purpose |
|---|---|
| Python | Core programming language |
| RAG | Context-aware information retrieval |
| FAISS | Vector similarity search |
| Hugging Face | AI/ML model ecosystem |
| Pandas | Data processing, where required |
| LangChain | AI orchestration, if used in the implementation |

## 🏗️ Project Architecture

The application follows a retrieval-augmented workflow:

1. User submits a health-related question.
2. The application processes the input.
3. Relevant information is retrieved from the knowledge base.
4. Retrieved context is passed to the language model.
5. The model generates a context-aware response.
6. The application presents the response to the user.

## 📂 Project Structure

```text
AI-Health-Assistant-RAG/
│
├── app.py
├── diet.py
├── rag.py
├── create_database.py
├── LLM_test.py
├── prompt.md
├── requirements.txt
├── README.md
├── .gitignore
├── .env.example
│
├── data/
│   └── Nutrition.pdf
│
├── screenshots/
└── docs/
```

## ⚙️ Installation & Setup

### 1. Clone the repository

```bash
git clone https://github.com/CodeWithArjun-del/AI-Health-Assistant-RAG.git
```

### 2. Navigate to the project directory

```bash
cd AI-Health-Assistant-RAG
```

### 3. Create a virtual environment

```bash
python -m venv venv
```

### 4. Activate the environment

Windows:

```bash
venv\Scripts\activate
```

### 5. Install dependencies

```bash
pip install -r requirements.txt
```

### 6. Configure environment variables

Create a `.env` file in the project root.

Add the API configuration required by your implementation.

Never upload your actual `.env` file or API credentials to GitHub.

### 7. Run the application

Use the appropriate application command based on the interface configured in `app.py`.

## 🔐 Security & Privacy

- API keys are stored in environment variables.
- Sensitive credentials are excluded through `.gitignore`.
- User-provided information should be handled responsibly.
- No confidential credentials should be committed to the repository.

## ⚠️ Medical Disclaimer

This project is intended for educational and informational purposes only.

It is not a substitute for professional medical advice, diagnosis, or treatment.

Users should consult qualified healthcare professionals for medical concerns.

## 🎯 Project Objectives

- Explore practical applications of Artificial Intelligence.
- Implement Retrieval-Augmented Generation.
- Integrate knowledge-based information retrieval.
- Develop an interactive AI-powered application.
- Explore AI-assisted nutrition and health information systems.

## 🔮 Future Enhancements

- Improved conversational memory.
- Enhanced document retrieval.
- Expanded nutrition knowledge base.
- Improved user interface.
- Better response evaluation and reliability.
- Additional AI model integrations.

## 👨‍💻 Developer

**Arjun Nain**

Computer Science & Engineering Student

GitHub: [@CodeWithArjun-del](https://github.com/CodeWithArjun-del)

---

⭐ If you find this project interesting, consider starring the repository!

Contributions, suggestions, and feedback are welcome.