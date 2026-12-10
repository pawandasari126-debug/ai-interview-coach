# 🎤 AI Interview Coach PRO

An AI-powered interview preparation platform built with **Python, Streamlit, and Groq AI**. It helps candidates prepare for technical and HR interviews through AI-generated questions, resume analysis, coding challenges, voice-based practice, webcam emotion analysis, and performance reports.

## 🚀 Live Demo

[Try AI Interview Coach PRO](https://ai-interview-coach-l03q.onrender.com/)

## ✨ Features

### 📄 AI Resume Analyzer
- ATS-style resume analysis and scoring
- Identification of strengths and weaknesses
- Missing skills detection
- Suggested job roles based on resume content

### 🎤 AI Interview Simulator
- HR Interview
- Data Analyst Interview
- Python Developer Interview
- AI/ML Engineer Interview
- Dynamic AI-generated interview questions
- Instant answer evaluation
- Question-wise scores and detailed feedback
- Final interview evaluation

### 🎙️ Voice Interview
- Speech-to-text recognition
- AI evaluation of spoken answers
- Communication feedback
- Voice-based interview practice

### 💻 Coding Interview
- Python and SQL coding questions
- Multiple difficulty levels
- AI-powered code evaluation
- Coding performance tracking

### 📹 Webcam Emotion Analysis
- Real-time facial emotion analysis
- Emotion-based confidence indicators
- Interview behaviour insights

### 📊 Reports Dashboard
- Overall interview performance
- Interactive charts and analytics
- Candidate readiness score
- AI-generated recommendations
- PDF interview report generation

## 📸 Application Screenshots

### 🏠 Home Dashboard
![Home Dashboard](screenshots/home-dashboard.png)

![Home Dashboard Details](screenshots/home-dashboard-details.png)

### ✨ Platform Features
![Platform Features](screenshots/platform-features.png)

### 🎯 AI Interview Simulator
![AI Interview](screenshots/ai-interview.png)

### 📄 Resume Analyzer
![Resume Analyzer](screenshots/resume-analyzer.png)

### 🎙️ Voice Interview
![Voice Interview](screenshots/voice-interview.png)

### 📷 Webcam Analysis
![Webcam Analysis](screenshots/webcam-analysis.png)

### 💻 Coding Round
![Coding Round](screenshots/coding-round.png)

### 📊 Reports Dashboard
![Reports Overview](screenshots/reports-overview.png)

![Reports Charts](screenshots/reports-charts.png)

![Reports Readiness and Activity](screenshots/reports-readiness-activity.png)

![AI Recommendations](screenshots/ai-recommendations.png)

---



## 🛠️ Tech Stack

| Category | Technologies |
|---|---|
| Frontend | Streamlit |
| Programming Language | Python |
| AI Integration | Groq API |
| AI Model | `openai/gpt-oss-120b` |
| Data Processing | Pandas, NumPy |
| Visualization | Plotly |
| Resume Processing | PyPDF |
| PDF Generation | ReportLab |
| Speech Recognition | SpeechRecognition |
| Text-to-Speech | gTTS |
| Computer Vision | OpenCV, DeepFace |
| Webcam Streaming | Streamlit WebRTC, PyAV |
| Machine Learning Support | TensorFlow, Keras |

## ⚙️ Installation and Setup

### 1. Clone the repository

```bash
git clone https://github.com/pawandasari126-debug/ai-interview-coach.git
```

### 2. Navigate to the project directory

```bash
cd ai-interview-coach
```

### 3. Create a virtual environment

```bash
py -3.11 -m venv .venv
```

Activate it in Windows PowerShell:

```powershell
.\.venv\Scripts\Activate.ps1
```

### 4. Install dependencies

```bash
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
```

### 5. Configure your Groq API key

Create a file named:

```text
.streamlit/secrets.toml
```

Add your API key:

```toml
GROQ_API_KEY = "YOUR_GROQ_API_KEY"
```

Get your API key from [Groq Console](https://console.groq.com/).

**Important:** Never upload your `secrets.toml` file or expose your API key publicly.

### 6. Run the application

```bash
python -m streamlit run app.py
```

The application will open in your browser.

## 📁 Project Structure

```text
ai-interview-simulator/
│
├── .streamlit/
│   ├── .gitignore
│   └── .python-version
│
├── app.py
├── camtest.py
├── requirements.txt
├── README.md
├── LICENSE
├── runtime.txt
│
└── .gitignore
```

The `.venv/`, API secrets, generated caches, and temporary files are excluded from version control.

## 🔄 Application Workflow

1. Upload your resume for AI-powered analysis.
2. Select an interview category.
3. Answer dynamically generated interview questions.
4. Practice speaking through voice interviews.
5. Solve Python and SQL coding challenges.
6. Use webcam-based emotion analysis.
7. Review your performance and download your interview report.

## 🔮 Future Improvements

- User authentication
- Cloud database integration
- AI avatar interviewer
- Multi-language interview support
- Company-specific interview questions
- Live coding environment
- Resume templates
- Leaderboards and achievements

## 👨‍💻 Author

**Pawan Dasari**

- GitHub: [pawandasari126-debug](https://github.com/pawandasari126-debug)
- Project Repository: [AI Interview Coach PRO](https://github.com/pawandasari126-debug/ai-interview-coach)

---

*Built as a practical AI-powered project to make interview preparation more interactive, accessible, and effective.*