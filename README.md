# AI Chatbot with Google Gemini

A beautiful, modern web-based AI chatbot powered by Google's Gemini API, featuring a responsive chat interface with real-time interactions.

## Features

- 🤖 Powered by Google Gemini 2.5 Flash model for advanced AI responses
- 💬 Real-time chat interface with instant message delivery
- 🎨 Modern, responsive UI with smooth animations and gradient backgrounds
- ⚡ Fast and efficient API integration using Flask and Google Generative AI
- 📱 Mobile-friendly design with adaptive layouts
- 🔄 Typing indicators for enhanced user experience
- 🛡️ Error handling with user-friendly messages
- 🎯 Message validation and input sanitization

## Setup Instructions

### Prerequisites

- Python 3.8 or higher
- A Google Gemini API key (obtain from [Google AI Studio](https://makersuite.google.com/app/apikey))

### 1. Clone or Download the Repository

Download the project files to your local machine.

### 2. Install Dependencies

```bash
pip install -r requirements.txt
```

### 3. Configure API Key

Update the `GEMINI_API_KEY` variable in `main.py` with your actual API key:

```python
GEMINI_API_KEY = "your_actual_api_key_here"
```

### 4. Run the Application

```bash
python main.py
```

### 5. Access the Chatbot

Open your web browser and navigate to:
```
http://localhost:5000
```

## Usage

1. Type your message in the input field
2. Press Enter or click the Send button
3. Wait for the AI response (typing indicator will show)
4. Continue the conversation!

## Testing

The project includes a test file to verify Gemini API integration:

### Run Tests

```bash
python test.py
```

This will test the API connection and generate a sample response.

## Project Structure

```
AI-CHAT_BOT/
├── main.py              # Flask backend server with API endpoints
├── test.py              # Test script for Gemini API integration
├── templates/
│   └── index.html       # Frontend chat interface with CSS and JavaScript
├── requirements.txt     # Python dependencies
├── README.md            # Project documentation
└── chatbot/             # Additional chatbot-related files (if any)
```

## API Endpoints

### GET /

Renders the main chat interface.

**Response:** HTML page with chat UI.

### POST /chat

Processes user messages and returns AI responses.

**Request Body:**
```json
{
  "message": "Your message here"
}
```

**Response (Success):**
```json
{
  "response": "AI generated response"
}
```

**Response (Error):**
```json
{
  "error": "Error description"
}
```

**Status Codes:**
- 200: Success
- 400: Bad Request (empty message)
- 500: Internal Server Error

## Error Handling

The application includes comprehensive error handling:

- **API Key Issues:** Check your Gemini API key configuration
- **Network Errors:** Ensure stable internet connection
- **Invalid Input:** Messages are validated before processing
- **Rate Limits:** Handle API rate limiting gracefully
- **Server Errors:** Generic error messages with logging

## API Configuration

The Gemini API key is configured in `main.py`. For production use, consider:

- Using environment variables: `os.getenv('GEMINI_API_KEY')`
- Storing the key in a secure configuration file
- Using a secrets management service like AWS Secrets Manager or Azure Key Vault

**Security Note:** Never commit API keys to version control.

## Technologies Used

- **Backend**: Flask 3.0.0 (Python web framework)
- **AI Model**: Google Gemini 2.5 Flash via google-generativeai 0.8.3
- **CORS Support**: Flask-CORS 4.0.0 for cross-origin requests
- **Frontend**: Pure HTML5, CSS3, and JavaScript (ES6+)
- **Styling**: Modern CSS with gradients, animations, and responsive design
- **Deployment**: Can be deployed on any server supporting Python/Flask

## Notes

- The chatbot uses the Gemini 2.5 Flash model for generating high-quality responses
- All messages are processed in real-time with minimal latency
- The interface includes typing indicators and smooth animations for better UX
- Messages are stored temporarily in the browser session
- The application runs on port 5000 by default (configurable in main.py)
- For production deployment, consider using Gunicorn or uWSGI as WSGI server

