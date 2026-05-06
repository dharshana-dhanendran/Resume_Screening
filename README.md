# RecruitAI — AI Resume Screening App

An AI-powered resume screening dashboard that analyzes candidate resumes against job descriptions and provides match scores, skill analysis, and hiring recommendations.

## Project Structure

```
Resume_Screening_app/
├── app.py                  ← Flask backend
├── requirements.txt        ← Python dependencies
├── README.md
└── templates/
    └── index.html          ← Dashboard UI  ← MUST be in templates/
```

> ⚠️ **Critical**: Flask requires HTML templates to be inside a `templates/` folder.
> The original error (`TemplateNotFound: index.html`) was caused by `index.html` being in the
> root folder instead of `templates/`.

## Setup Instructions

### 1. Install dependencies
```bash
pip install -r requirements.txt
```

### 2. Set your OpenAI API key
Open `app.py` and replace `YOUR_API_KEY_HERE`:
```python
client = OpenAI(api_key="sk-your-actual-key-here")
```
Or set it as an environment variable (more secure):
```bash
# Windows
set OPENAI_API_KEY=sk-your-actual-key-here

# Mac/Linux
export OPENAI_API_KEY=sk-your-actual-key-here
```

### 3. Run the app
```bash
python app.py
```

Open your browser at: **http://127.0.0.1:5000**

## Features

- Upload resumes in **PDF or DOCX** format
- Paste any job description
- AI returns:
  - **Match percentage** (0–100%)
  - **Skills found** in the resume
  - **Missing skills** from the job description
  - **Experience level** assessment
  - **Key strengths** of the candidate
  - **Hiring recommendation** (Highly Recommended / Recommended / Consider / Not Recommended)
  - **Summary** paragraph
- Animated score ring with color coding
- Drag & drop file upload
- Full error handling and validation
- Responsive, dark-theme dashboard UI

## AI Workflow

1. User uploads a resume (PDF/DOCX) and pastes a job description
2. Backend extracts text using `pdfplumber` (PDF) or `python-docx` (DOCX)
3. Both texts are sent to **GPT-4o-mini** with a structured prompt
4. The model returns a JSON object with match score, skill gaps, and recommendation
5. Frontend renders the results as an interactive dashboard with animated visuals
