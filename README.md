# AI Assistant 🤖

A Python-based AI assistant that uses Ollama's local language models to provide intelligent responses through both voice and text interfaces.

## 💻 Features
- **Voice Interaction**: Speak to your assistant using voice commands
- **Text Interaction**: Type your queries directly
- **Local LLM Integration**: Powered by Ollama (llama3.2:latest)
- **Text-to-Speech**: Assistant responds with voice output
- **GUI Interface**: User-friendly graphical interface option
- **No Internet Required**: Runs completely offline using local models

## 🚀 How to Run

1. Clone the repo:
```bash
git clone https://github.com/SanjilDsilva/ai-assistant.git
cd ai-assistant
```

2. Set up the virtual environment:
```bash
python -m venv venv
.\venv\Scripts\activate  # Windows
# or
source venv/bin/activate  # Linux/Mac
```

3. Install dependencies:
```bash
pip install -r requirements.txt
```

4. Start Ollama server (if not already running):
```bash
ollama serve
```

5. Run the assistant:
```bash
# CLI version (voice/text)
python assistant.py

# GUI version
python gui.py
```

## 🎤 Usage

### CLI Mode
When you run `assistant.py`, you'll be prompted to choose:
- **Voice mode**: Speak your commands (requires microphone)
- **Text mode**: Type your queries

### Commands
- Say or type your questions/commands
- Say "exit", "quit", or "bye" to end the session

## ✍️ Example Interaction
```
Choose interaction mode (voice/text): text
You: What's the weather like today?
Assistant: I'm a local AI assistant without internet access, so I can't check current weather. However, I can help you with many other tasks!
```

## 🛠 Built With
- **Python** - Core programming language
- **Ollama** - Local LLM server
- **Llama3.2** - Language model
- **SpeechRecognition** - Voice input processing
- **pyttsx3** - Text-to-speech synthesis
- **CustomTkinter** - Modern GUI framework

## 📋 Requirements
- Python 3.7+
- Ollama installed and running
- Microphone (for voice mode)
- Speakers/headphones (for voice output)

## 📄 License
MIT License

---

Made with ❤️ by [Sanjil Dsilva](https://github.com/SanjilDsilva)