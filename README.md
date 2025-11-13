# Conversational AI System with Persistent Thread Management and Real-time Streaming

## Overview
**Project Title:** Conversational AI System with Persistent Thread Management and Real-time Streaming

This project is a robust, full-stack conversational AI agent developed using the **LangGraph** framework. It features a modern **Streamlit** interface, thread persistence via database integration, and real-time output streaming for an enhanced user experience. 

*Note: The repository name used in source references is `chatbot-in-langgraph`.*

## Key Features
The following advancements were developed to create a high-value conversational agent:

| Feature | Details |
| :--- | :--- |
| **Persistent Storage** | Replaced the in-memory checkpointer with a **SQLite Saver** to integrate the LangGraph backend with a database. This ensures that conversation history is retained even if the application closes or the page is refreshed. |
| **Dynamic Thread Management** | Implemented "Resume Chat" capability, allowing users to start new conversations (New Chat) and seamlessly switch between existing, stored threads. Unique thread IDs are generated programmatically using the `uuid` library. |
| **Real-time Streaming** | Integrated token-by-token output using `st.write_stream`. This provides a typewriter effect, significantly improving the user experience by reducing wait times for long LLM responses (e.g., essays or code blocks). |
| **Streamlit User Interface (UI)** | Built a clean web interface using the **Streamlit** library. The UI includes core components like `st.chat_message` and `st.chat_input`, along with a dynamic sidebar for thread navigation. |
| **Core AI Logic** | The agent workflow is managed by **LangGraph**, which defines the execution flow between nodes. The system includes short-term memory to recall past messages within the current conversation thread. |

## Technologies Used
* **Core Frameworks:** LangGraph, Streamlit
* **AI/Messaging:** LangChain, Human Message class
* **Persistence/Memory:** LangGraph Checkpoint SQLite (for database saving)
* **Utility:** `uuid` (for dynamic thread ID generation)

## Installation and Setup

Follow these steps to get the code operational:

### 1. Install Dependencies
Ensure you have Python installed, then install the required packages:

```bash
pip install langchain langgraph streamlit langgraph-checkpoint-sqlite uuid python-dotenv
```

### 2. Environment Variables
Create a `.env` file in the root directory to store sensitive information, specifically your OpenAI API key:

```text
LLM_API_KEY=your_api_key_here
```
### 3. Running the Application
Execute the Streamlit frontend file using the following command:

```bash
streamlit run streamlit_frontend_database.py
