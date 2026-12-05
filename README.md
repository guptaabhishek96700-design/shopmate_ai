# ShopMate — AI E-Commerce Shopping Assistant

A beginner-friendly chatbot built with the same core stack and learning concepts as the uploaded AI Resume Analyzer project: Python, Streamlit, OpenAI SDK, python-dotenv, JSON structured output, and a two-step LLM workflow (prompt chaining).

## Features
- Chat interface with conversation history during the current session
- Product discovery and budget-based recommendations using the supplied catalogue
- Product comparisons
- Answers about demo return/refund and delivery policies
- Intent extraction into JSON (LLM call #1), followed by response generation (LLM call #2)
- Clear chat button

## Project structure
```text
 e-commerce-shopping-assistant/
 ├── app.py
 ├── .env.example
 ├── .gitignore
 ├── requirements.txt
 ├── README.md
 └── data/
     └── knowledge.txt
```

## Windows setup (VS Code / Command Prompt)
1. Extract the ZIP and open the `ecommerce-shopping-assistant` folder in VS Code.
2. Open the terminal in that folder.
3. Create a virtual environment:
   ```cmd
   python -m venv .venv
   ```
4. Activate it:
   ```cmd
   .venv\Scripts\activate
   ```
5. Install dependencies:
   ```cmd
   pip install -r requirements.txt
   ```
6. Create `.env` from the template:
   ```cmd
   copy .env.example .env
   ```
7. Open `.env` and add your own OpenAI API key. Keep this key private. API usage may incur charges.
8. Run the app:
   ```cmd
   streamlit run app.py
   ```
9. Open the local URL shown in the terminal, usually http://localhost:8501.

## How the two-step workflow works
```text
Customer message + recent chat
          |
          v
LLM Call #1: understand_customer_message()
          |
          v
Structured JSON (intent, budget, category, preferences)
          |
          v
LLM Call #2: generate_assistant_reply()
          |
          v
Answer shown in Streamlit chat
```

## Customize the chatbot knowledge
Edit `data/knowledge.txt` and replace the sample products, prices, features, return policy, delivery details and support contact with verified information from your own store. The included catalogue and policies are illustrative demo data, not real merchant information.

## Important limitations
- No database or permanent chat storage; history resets when the Streamlit session is cleared.
- No live inventory, order tracking, checkout, payment or refund processing.
- The assistant can only answer store-specific questions from `data/knowledge.txt` and the conversation.
- This project does not implement RAG, embeddings, vector databases or agents, matching the intentionally small scope of the supplied starter project.
