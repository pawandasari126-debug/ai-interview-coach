# 🎤 AI Interview Coach PRO

An AI-powered interview preparation platform built using **Python, Streamlit, and Groq AI**.

AI Interview Coach PRO helps candidates prepare for technical and HR interviews through intelligent resume analysis, AI-generated interview questions, voice-based practice, coding challenges, webcam-based facial emotion analysis, and personalized performance reports.

🚀 **[Live Demo](https://ai-interview-coach-l03q.onrender.com/)** | 💻 **[GitHub Repository](https://github.com/pawandasari126-debug/ai-interview-coach)**

---

## ✨ Key Features

### 📄 AI Resume Analyzer
- ATS-style resume analysis and scoring.
- Identification of strengths and weaknesses.
- Missing skills detection.
- Suggested job roles based on resume content.

### 🎤 AI Interview Simulator
- Multiple interview categories:
  - HR Interview
  - Data Analyst
  - Python Developer
  - AI/ML Engineer
- Dynamically generated interview questions.
- AI-powered answer evaluation.
- Question-wise scores and detailed feedback.
- Final interview performance evaluation.

### 🎙️ Voice Interview
- Speech-to-text recognition.
- AI evaluation of spoken answers.
- Communication feedback.
- Interactive voice-based interview practice.

### 💻 AI Coding Interview
- Python and SQL coding challenges.
- Multiple difficulty levels: Easy, Medium, Hard.
- AI-powered code evaluation.
- Coding performance tracking.

### 📹 Webcam Emotion Analysis
- Real-time facial emotion analysis.
- Emotion-based indicators.
- Interview behaviour insights.

*Note: Facial emotion analysis provides experimental visual indicators and should not be treated as a scientifically validated measurement of confidence, personality, or interview performance.*

### 📊 Reports & Analytics Dashboard
- Overall interview performance.
- Interactive charts and analytics.
- Candidate readiness score.
- AI-generated recommendations.
- PDF interview report generation.

---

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

### 💻 Coding Interview

![Coding Round](screenshots/coding-round.png)

### 📊 Reports & Analytics

![Reports Overview](screenshots/reports-overview.png)

![Reports Charts](screenshots/reports-charts.png)

![Reports Readiness and Activity](screenshots/reports-readiness-activity.png)

![AI Recommendations](screenshots/ai-recommendations.png)

---

## 🛠️ Technology Stack

| Category | Technologies |
|---|---|
| Frontend & Application Framework | Streamlit |
| Programming Language | Python |
| AI Integration | Groq API |
| AI Model | `openai/gpt-oss-120b` |
| Data Processing | Pandas, NumPy |
| Data Visualization | Plotly |
| Resume Processing | PyPDF |
| PDF Generation | ReportLab |
| Speech Recognition | SpeechRecognition |
| Text-to-Speech | gTTS |
| Computer Vision | OpenCV, DeepFace |
| Webcam Streaming | Streamlit WebRTC, PyAV |
| Machine Learning Support | TensorFlow, Keras |

---

## ⚙️ Installation & Setup

### Prerequisites

- Python 3.11
- Git
- Groq API key

### 1. Clone the repository

```bash
git clone https://github.com/pawandasari126-debug/ai-interview-coach.git
```

### 2. Navigate to the project directory

```bash
cd ai-interview-coach
```

### 3. Create a virtual environment

```powershell
py -3.11 -m venv .venv
```

Activate it using Windows PowerShell:

```powershell
.\.venv\Scripts\Activate.ps1
```

### 4. Install dependencies

```bash
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
```

### 5. Configure your Groq API key

Create the following file:

`.streamlit/secrets.toml`

Add your API key:

```toml
GROQ_API_KEY = "YOUR_GROQ_API_KEY"
```

Get your API key from the [Groq Console](https://console.groq.com/).

**Security:** Never commit your API keys, `secrets.toml`, or other sensitive credentials to GitHub.

### 6. Run the application

```bash
python -m streamlit run app.py
```

The application will open in your default browser.

---

## 🔄 Application Workflow

1. Upload your resume for AI-powered analysis.
2. Select an interview category.
3. Answer dynamically generated interview questions.
4. Practice communication through voice interviews.
5. Solve Python and SQL coding challenges.
6. Explore webcam-based facial emotion analysis.
7. Review interview performance and AI recommendations.
8. Generate and download your interview report.

---

## 📁 Project Structure

```text
ai-interview-coach/
│
├── .streamlit/
│   ├── .gitignore
│   └── .python-version
│
├── screenshots/
│   ├── home-dashboard.png
│   ├── home-dashboard-details.png
│   ├── platform-features.png
│   ├── ai-interview.png
│   ├── resume-analyzer.png
│   ├── voice-interview.png
│   ├── webcam-analysis.png
│   ├── coding-round.png
│   ├── reports-overview.png
│   ├── reports-charts.png
│   ├── reports-readiness-activity.png
│   └── ai-recommendations.png
│
├── app.py
├── camtest.py
├── requirements.txt
├── README.md
├── LICENSE
├── runtime.txt
└── .gitignore
```

Virtual environments, API secrets, generated caches, and temporary files are excluded from version control.

---

## 🌐 Deployment

The application is deployed using **Render**.

**Live Application:** https://ai-interview-coach-l03q.onrender.com/

Deployment requires appropriate environment configuration, API credentials, and browser permissions for supported features.

---

## 🔮 Future Improvements

- User authentication and personalized profiles.
- Cloud database integration.
- AI avatar interviewer.
- Multi-language interview support.
- Company-specific interview preparation.
- Integrated live coding environment.
- Resume templates and optimization.
- Leaderboards and achievements.

---

## 👨‍💻 Author

**Pawan Dasari**

Information Technology Student | Aspiring AI/ML Engineer

- **GitHub:** [pawandasari126-debug](https://github.com/pawandasari126-debug)
- **Project:** [AI Interview Coach PRO](https://github.com/pawandasari126-debug/ai-interview-coach)
- **Live Demo:** [Try the Application](https://ai-interview-coach-l03q.onrender.com/)

---

*Built with Python and AI to make interview preparation more interactive, accessible, and effective.*

