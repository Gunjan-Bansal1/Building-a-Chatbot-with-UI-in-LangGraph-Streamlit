# 🤖 AI Chatbot with LangGraph & Streamlit

![Python](https://img.shields.io/badge/Python-3.9%2B-blue?style=for-the-badge&logo=python&logoColor=white)
![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?style=for-the-badge&logo=streamlit&logoColor=white)
![LangGraph](https://img.shields.io/badge/LangGraph-Stateful_AI-orange?style=for-the-badge)
![OpenAI](https://img.shields.io/badge/OpenAI-GPT_4-green?style=for-the-badge&logo=openai&logoColor=white)

## 📖 Project Overview

This project is a **Stateful AI Chatbot** tailored to demonstrate the power of **LangGraph** for managing conversation history and state, coupled with **Streamlit** for a modern, interactive user interface.

Unlike simple request-response bots, this application uses **LangGraph's StateGraph** to maintain a persistent memory of the conversation, allowing for more natural and context-aware interactions.

### 🌟 Key Features

*   **🧠 Intelligent Memory**: Utilizes `MemorySaver` from LangGraph to persist conversation context across multiple turns.
*   **⚡ Interactive UI**: Built with Streamlit for a responsive and clean chat interface.
*   **🔗 Seamless Integration**: Connects the frontend logic directly to the LangGraph backend.
*   **🛡️ Robust Error Handling**: Includes graceful handling of API errors (like Quota limits) to ensure a smooth user experience.

---

## 🛠️ Tech Stack

*   **Frontend**: [Streamlit](https://streamlit.io/)
*   **Orchestration**: [LangGraph](https://python.langchain.com/docs/langgraph)
*   **LLM Provider**: [OpenAI](https://openai.com/) (GPT Models)
*   **Language**: Python

---

## 🚀 Getting Started

Follow these steps to set up the project locally.

### 1. Clone the Repository

```bash
git clone <repository-url>
cd <repository-directory>
```

### 2. Install Dependencies

Ensure you have Python installed. It's recommended to use a virtual environment.

```bash
# Create virtual environment
python -m venv myvenv

# Activate virtual environment (Windows)
.\myvenv\Scripts\activate

# Install requirements
pip install -r requirements.txt
```

### 3. Configure Environment Variables

Create a `.env` file in the root directory and add your OpenAI API key:

```env
OPENAI_API_KEY=your_openai_api_key_here
```

### 4. Run the Application

Launch the Streamlit frontend:

```bash
streamlit run streamlit_frontend.py
```

---

## 📂 Project Structure

| File | Description |
| :--- | :--- |
| `streamlit_frontend.py` | **The User Interface**. Handles user input, displays chat history, and routes messages to the backend. |
| `langgraph_backend.py` | **The Brain**. Defines the LangGraph `StateGraph`, `ChatState`, and the `chat_node` logic that communicates with OpenAI. |
| `requirements.txt` | List of Python dependencies required to run the project. |
| `.env` | Stores sensitive configuration (API Keys). |

---

## 🧠 How It Works

1.  **User Input**: The user types a message in the Streamlit interface.
2.  **State Update**: The message is added to the session state and passed to the LangGraph `chatbot`.
3.  **Graph Execution**: 
    *   The `chatbot` (compiled StateGraph) receives the message.
    *   It executes the `chat_node`, which sends the conversation history to OpenAI.
4.  **Response**: The LLM's response is returned, stored in the graph's memory, and displayed on the Streamlit UI.

---

## 🤝 Contributing

Contributions are welcome! Please feel free to submit a Pull Request.
