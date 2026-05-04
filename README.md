📄 PDF to Audio Converter using Flask & Text-to-Speech

A web-based application that converts PDF documents into spoken audio using Flask and Text-to-Speech (TTS) technology. This tool helps users listen to documents instead of reading them, making it ideal for accessibility and productivity.

🚀 Features
📥 Upload PDF files بسهولة
🔊 Convert text content into audio
🎧 Download or play audio output
🌐 Simple web interface using Flask
⚡ Fast and efficient text processing
🛠️ Tech Stack
Backend: Python, Flask
Text-to-Speech: pyttsx3 / gTTS (based on your implementation)
PDF Processing: PyPDF2 / pdfplumber
Frontend: HTML, CSS
📂 Project Structure
PDF-to-Audio-Converter/
│
├── static/              # CSS, JS files
├── templates/           # HTML templates
├── uploads/             # Uploaded PDF files
├── output/              # Generated audio files
│
├── app.py               # Main Flask application
├── requirements.txt     # Dependencies
└── README.md            # Project documentation
⚙️ Installation & Setup
Clone the repository
git clone https://github.com/your-username/PDF-to-Audio-Converter.git
cd PDF-to-Audio-Converter
Create virtual environment (optional but recommended)
python -m venv venv
venv\Scripts\activate   # Windows
Install dependencies
pip install -r requirements.txt
▶️ Usage
Run the Flask app:
python app.py
Open your browser:
http://127.0.0.1:5000/
Upload a PDF file and convert it to audio 🎧


💡 Use Cases
👨‍🎓 Students listening to study material
👁️ Visually impaired users
📚 Multitasking (listen while working)
🔧 Future Improvements
🌍 Multi-language support
🎙️ Voice customization
☁️ Cloud storage integration
📱 Mobile-friendly UI
