🚨 Hallucination-Aware GenAI System with Self-Auditing and Confidence Analysis

This project is an intelligent Generative AI system that not only generates answers to user queries but also evaluates its own responses to identify potential hallucinations. The system analyzes each generated sentence and classifies it as Verified, Inferred, or Speculative, helping users understand the reliability of AI-generated content.

📹 Features

• Natural language question answering using a Large Language Model (LLM)

• Self-auditing AI mechanism for response evaluation

• Sentence-level classification into:

* Verified
* Inferred
* Speculative

• Confidence score calculation for generated responses

• Color-coded visualization of reliability levels

• Hallucination statistics dashboard

• Pie chart visualization of response reliability distribution

• Interactive web interface using Streamlit

🛠️ Tech Stack

• Python

• Streamlit

• Groq API / Llama 3.1 Model

• NLTK (Natural Language Processing)

• Matplotlib

• Prompt Engineering

• Generative AI (LLM-Based Architecture)

🖥️ How to Run

1. Clone or download the repository

2. Create and activate a virtual environment

3. Install dependencies:

pip install -r requirements.txt

4. Add your Groq API key in the .env file:

GROQ_API_KEY=your_api_key_here

5. Run the application:

streamlit run interface/ui.py

6. Open the browser at:

http://localhost:8501

7. Enter any question and click "Generate Answer"

The system will generate a response, analyze each sentence, assign reliability labels, calculate confidence scores, and display visual analytics.

🎮 Workflow

User Question
↓
Answer Generation using LLM
↓
Sentence Segmentation
↓
Hallucination Analysis
↓
Classification:
Verified / Inferred / Speculative
↓
Confidence Score Computation
↓
Visualization Dashboard

📌 Note

• The current system performs LLM-based self-evaluation.

• Classification is based on semantic analysis and model reasoning.

• Future versions can integrate external knowledge sources such as Wikipedia or Retrieval-Augmented Generation (RAG) for real-time fact verification.

🔗 Project Status

✅ Completed and Tested

✅ Working Web Interface

✅ Hallucination Detection Module Implemented

✅ Confidence Scoring and Visualization Implemented

🚀 Ready for Demonstration and Academic Presentation
