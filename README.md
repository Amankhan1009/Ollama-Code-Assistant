# 🚀 CodeGuru LLM Chat Interface (Ollama + Gradio)

A lightweight chatbot interface powered by a locally running LLM using **Ollama** and **Gradio**. This project allows users to interact with a custom model (`codeguru`) through a simple web UI while maintaining conversation history.

---

## 📌 Features

* 💬 Interactive chatbot UI using Gradio
* 🔗 Connects to local Ollama API (`http://localhost:11434`)
* 🧠 Maintains conversation history for context-aware responses
* ⚡ Fast, minimal, and easy to set up
* 🛠 Built with Python

---

## 🏗️ Project Structure

```
.
├── app.py              # Main application logic
├── requirements.txt    # Project dependencies
└── README.md           # Documentation
```

---

## ⚙️ Requirements

Install dependencies using:

```
pip install -r requirements.txt
```

### Dependencies

* langchain
* gradio

---

## 🧠 Model Setup (Ollama)

Make sure **Ollama** is installed and running locally.

### 1. Start Ollama server

```
ollama serve
```

### 2. Pull or use your model

```
ollama pull codeguru
```

> You can replace `codeguru` with any other model name.

---

## ▶️ Running the Application

Run the app:

```
python app.py
```

After running, a Gradio interface will open in your browser.

---

## 💻 How It Works

1. User enters a prompt in the UI
2. Prompt is added to conversation history
3. Combined prompt is sent to Ollama API
4. Model generates a response
5. Response is displayed on the UI

---

## 🔄 API Configuration

The app uses the following endpoint:

```
http://localhost:11434/api/generate
```

You can modify this inside `app.py` if needed.

---

## 🧪 Example Usage

* Start Ollama

* Run the app

* Enter a prompt like:

  Write a Python function for binary search

* Get AI-generated output instantly

---

## ⚠️ Important Notes

* Ensure Ollama is running before starting the app
* The model name must match (`codeguru`)
* Works offline once the model is downloaded

---

## 🚀 Future Improvements

* Chat-style UI (like ChatGPT)
* Streaming responses
* Multiple model selection
* Docker support
* Authentication system

---

## 👨‍💻 Author

**Md Aman Alam**

* Computer Science Student
* Interested in Machine Learning, GenAI, and Cloud

---

## 📄 License

This project is open-source and free to use.
