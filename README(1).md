# 📌 Pick-Ping – AI-Powered HR Resume Screening Tool

## 📖 Overview
Pick-Ping is an AI-assisted HR automation tool designed to simplify the hiring process.  
It enables HR teams to upload multiple resumes and a job description, then automatically:
- Extracts candidate details (name, email, skills)
- Matches resumes against required job criteria
- Shortlists candidates meeting a configurable threshold
- Sends automated emails to qualified applicants

This project was built as part of a group initiative to demonstrate **AI + automation** in recruitment.

---

## 🚀 Features
✅ Upload multiple resumes at once  
✅ Extract candidate details using NLP-based parsing  
✅ Match candidates against job requirements with scoring  
✅ Define threshold % for shortlisting (e.g., 70%)  
✅ Automated email notifications to selected candidates  
✅ Lightweight **FastAPI backend** with simple **HTML frontend**

---

## 🛠️ Tech Stack
- **Backend**: FastAPI (Python)
- **Frontend**: HTML, CSS, JavaScript
- **Database**: JSON / in-memory (extensible to DB)
- **Email Service**: SMTP (configurable in `.env`)
- **Environment Management**: `.env` (hidden via `.gitignore`)

---

## 📂 Project Structure
AI_Project1/

│── app/

│ ├── main.py # FastAPI entry point

│ ├── extract.py # Resume data extraction

│ ├── matching.py # Candidate-job matching logic

│ ├── emailer.py # Email automation

│ ├── scheduler.py # Scheduling jobs

│ ├── utils.py # Helper functions

│ └── schemas.py # Pydantic models

│
│── templates/

│ └── index.html # Resume upload form

│
│── requirements.txt # Dependencies

│── .env.example # Environment variables (safe example)



---

## ⚙️ Installation & Setup

1. **Clone the repo**
   ```bash
   git clone https://github.com/EmanAslam221522/Pick-Ping.git
   cd Pick-Ping

2. **Create virtual environment**

    python3 -m venv .venv
    source .venv/bin/activate

3. **Install dependencies**

    pip install -r requirements.txt

4.  **Setup environment**


   

    Copy .env.example to .env

    Add your email credentials:

    SMTP_SERVER=smtp.gmail.com

    SMTP_PORT=587

    EMAIL_USER=your_email@example.com

    EMAIL_PASS=your_password



5.  **Run the app**

    uvicorn app.main:app --reload

6.  **Open in browser:**

    http://127.0.0.1:8000



📬 Usage

Enter Job Title, Required Skills, Threshold %

Upload multiple resumes (PDF/DOCX)

Tool automatically:

Extracts details

Matches candidates

Sends emails to shortlisted candidates

👥 Team Roles

Backend Development → Resume parsing, API, matching logic

Frontend Development → HTML form integration

Email Automation → SMTP + templating

Project Coordination → Documentation, testing, deployment

🚀 Deployment

The project can be deployed on:

Heroku / Render → via GitHub repo

Docker → by containerizing FastAPI app

Cloud Platforms → Railway / AWS / GCP (add .env in settings)

📈 Future Enhancements

Integrate advanced NLP models for smarter resume parsing

Add database support for storing applicants

Build a dashboard for HR managers

Multi-language support

📜 License

This project is licensed under the MIT License.



