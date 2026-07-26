# Google Question and Answer System Based on LangChain

An AI-powered Question and Answer System built using **LangChain**, **Google PaLM API**, **FAISS**, **Hugging Face Instructor Embeddings**, and **Streamlit**. The application enables users to ask natural language questions from a knowledge base created using a real-world FAQ dataset and receive accurate, context-aware answers in seconds.

---

## 🚀 Project Highlights

- Built an intelligent Question & Answer system using Large Language Models (LLMs).
- Uses a real FAQ dataset from Codebasics to simulate a production knowledge base.
- Generates semantic embeddings using Hugging Face Instructor Embeddings.
- Stores embeddings in a FAISS vector database for efficient similarity search.
- Provides an interactive web interface using Streamlit.
- Delivers accurate and context-aware answers in real time.

---

## ✨ Features

- AI-powered Question Answering
- LangChain Framework Integration
- Google PaLM API
- FAISS Vector Database
- Hugging Face Instructor Embeddings
- Interactive Streamlit Web Interface
- Fast Semantic Search
- Easy Knowledge Base Creation

---

## 🛠️ Technologies Used

- Python
- LangChain
- Google PaLM API
- Streamlit
- Hugging Face Instructor Embeddings
- FAISS
- Pandas
- Python-dotenv

---

## 📂 Project Structure

```
Google-Question-and-Answer-System-Based-/
│── main.py
│── langchain_helper.py
│── requirements.txt
│── .env
│── faiss_index/
│── README.md
```

---

## 📦 Installation

### 1. Clone the Repository

```bash
git clone https://github.com/itskaju/Google-Question-and-Answer-System-Based-.git
cd Google-Question-and-Answer-System-Based-
```

### 2. Install Dependencies

```bash
pip install -r requirements.txt
```

### 3. Configure Google API Key

Create a `.env` file in the project root and add:

```env
GOOGLE_API_KEY="your_google_api_key"
```

---

## ▶️ Run the Application

Start the Streamlit application:

```bash
streamlit run main.py
```

The application will open automatically in your web browser.

---

## 📚 How It Works

1. Load the FAQ dataset.
2. Generate text embeddings using Hugging Face Instructor Embeddings.
3. Store embeddings in a FAISS vector database.
4. Enter a question through the Streamlit interface.
5. LangChain retrieves the most relevant documents.
6. Google PaLM generates a contextual answer based on the retrieved information.

---

## 💬 Sample Questions

- Do you provide internship opportunities?
- Do you offer EMI payment options?
- Do you have a JavaScript course?
- Should I learn Power BI or Tableau?
- Can I use Power BI on a Mac?
- How can I enable Power Pivot?

---

## 📁 Project Files

| File | Description |
|------|-------------|
| `main.py` | Streamlit application entry point |
| `langchain_helper.py` | LangChain implementation and retrieval logic |
| `requirements.txt` | Project dependencies |
| `.env` | Stores Google API Key |
| `faiss_index/` | Vector database generated after indexing |

---

## 🔮 Future Improvements

- Support PDF and document uploads
- Multi-document knowledge base
- Chat history support
- Source citations
- User authentication
- Deployment on Streamlit Cloud

---

## 🤝 Contributing

Contributions are welcome. Feel free to fork this repository, create a feature branch, and submit a pull request.

---

## 📄 License

This project is intended for educational purposes.

---

## 👩‍💻 Author

**Kajal Kumari**

GitHub: https://github.com/itskaju
