Python AI Chatbot with Context Memory

Project Description

A simple AI chatbot developed using Python and Google's Gemini API. It allows users to interact with an AI assistant through the terminal. The chatbot maintains conversation context, allowing it to remember previous questions and answers during the current session.

Features

- User name personalization.
- AI-powered responses using Gemini API.
- Context-aware conversations.
- Stores previous user questions and AI responses.
- Continuous conversation until the user exits.
- Error handling for API issues.
- Secure API key management using ".env".

Technologies Used

- Python
- Google Gemini API
- Google GenAI SDK
- Python-dotenv

Project Structure

AI-Chatbot/
│
├── main.py
├── .env
├── .gitignore
├── requirements.txt
└── README.md

Installation

1. Clone the Repository

git clone YOUR_GITHUB_REPOSITORY_URL

2. Open Project Folder

cd AI-Chatbot

3. Install Required Libraries

pip install google-genai python-dotenv

4. Configure API Key

Create a ".env" file and add:

GEMINI_API_KEY=your_api_key_here

5. Run the Application

python main.py

How It Works

1. The chatbot loads the Gemini API key from the ".env" file.
2. The user enters their name.
3. The user asks questions through the terminal.
4. Previous questions and AI responses are stored in chat history.
5. Gemini uses the stored conversation context to generate relevant responses.
6. The chatbot continues until the user types "exit".

Sample Interaction

PYTHON AI CHATBOT

Enter your name: Chithirai Selvi

Welcome Chithirai Selvi!

Chithirai Selvi: My name is Chithirai Selvi.
AI: Nice to meet you, Chithirai Selvi!

Chithirai Selvi: What is my name?
AI: Your name is Chithirai Selvi.

Chithirai Selvi: exit
Thank you for using the chatbot!

Future Enhancements

- Persistent conversation storage.
- Graphical user interface.
- Voice-based interaction.
- Multilingual chatbot support.

Author

Developed as a Python Generative AI project.

License

This project is developed for educational purposes.
