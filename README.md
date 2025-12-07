# AI-Powered Email Responder

## 🔥 Overview
An intelligent email response generation tool powered by DeepSeek-R1 (via Ollama) that creates professional, contextually appropriate email responses based on incoming emails. Built with both a FastAPI REST API and a Gradio web interface, this tool is perfect for customer support teams, sales professionals, and anyone who needs to generate high-quality email responses quickly.

The application demonstrates advanced NLP capabilities for email composition, making it ideal for automating customer service responses, improving response times, and maintaining consistent communication quality.

## 🎯 Key Features
- **Intelligent Email Generation**: Uses DeepSeek-R1 to generate contextually appropriate email responses
- **Tone Customization**: Choose from Formal, Casual, or Friendly tones
- **Professional Output**: Generates polite, clear, and professional responses
- **Dual Interface Options**: FastAPI REST API for programmatic access and Gradio web UI for interactive use
- **Local LLM Deployment**: Runs entirely on-premises using Ollama, ensuring data privacy
- **Real-time Processing**: Fast response times for immediate email generation

## 🧠 Tech Stack
- **Python 3.x**
- **FastAPI**: High-performance REST API framework
- **Gradio**: Interactive web interface for ML models
- **Ollama**: Local LLM runtime for DeepSeek-R1
- **requests**: HTTP client for API communication

## 🏗️ Architecture / Flow
- User pastes incoming email content via Gradio UI or POST request
- User selects desired tone (Formal, Casual, or Friendly)
- Application sends email content and tone preference to local Ollama instance
- LLM generates an appropriate email response matching the tone
- Generated response is returned to the user
- Error handling ensures graceful degradation if the LLM service is unavailable

## 🚀 Getting Started

### 1️⃣ Prerequisites
- Python 3.8 or higher
- Ollama installed and running locally
- DeepSeek-R1 model downloaded in Ollama

### 2️⃣ Install Ollama and DeepSeek-R1
```bash
# Install Ollama (visit https://ollama.ai for installation instructions)
# Pull the DeepSeek-R1 model
ollama pull deepseek-r1
```

### 3️⃣ Clone the repository
```bash
git clone https://github.com/Gaurav-Ds/ai-email-responder.git
cd ai-email-responder
```

### 4️⃣ Install dependencies
```bash
pip install -r requirements.txt
```

### 5️⃣ Run the application

**Option A: Gradio Web Interface**
```bash
python email_responder.py
```
Then open your browser to the URL shown (typically `http://127.0.0.1:7860`)

**Option B: FastAPI REST API**
```bash
uvicorn app:app --reload
```
API will be available at `http://127.0.0.1:8000`
- API Documentation: `http://127.0.0.1:8000/docs`

### 6️⃣ Usage Examples

**Gradio Interface:**
1. Launch `email_responder.py`
2. Paste the incoming email content
3. Select the desired tone (Formal, Casual, or Friendly)
4. Click submit to get an AI-generated email response

## 📝 Project Structure
```
.
├── app.py                 # FastAPI REST API implementation
├── email_responder.py     # Gradio web interface
├── requirements.txt       # Python dependencies
├── README.md             # Project documentation
└── .gitignore           # Git ignore rules
```

## 🔧 Configuration
- **Ollama URL**: Default is `http://localhost:11434/api/generate`
- **Model**: DeepSeek-R1 (configurable in code)
- **Available Tones**: Formal, Casual, Friendly

## 🤝 Contributing
Contributions are welcome! Please feel free to submit a Pull Request.

## 📄 License
This project is open source and available under the MIT License.

## 👤 Author
**Gaurav-Ds**
- GitHub: [@Gaurav-Ds](https://github.com/Gaurav-Ds)

---

⭐ If you find this project helpful, please consider giving it a star!

