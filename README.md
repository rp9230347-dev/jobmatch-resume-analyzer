# JobMatch: Job Portal with Resume Analyzer

A web application where job seekers upload a resume, see how well it matches every job, and find out which skills are missing. Recruiters get applicants ranked by match score. Built as a BCA final year project.

## Features
- Job seeker: register, upload resume (PDF/DOCX/TXT), search jobs, apply, track status
- Resume analyzer: ATS-style score, section and contact checks, improvement tips
- Job matching: match % on every job, matched and missing skills
- Recruiter: post jobs, view applicants ranked by match score, shortlist / reject / hire
- Admin: manage users and jobs
- Role-based access (seeker / recruiter / admin) with hashed passwords

## How matching works
Score = 60% skill overlap + 40% TF-IDF cosine similarity between the resume text and the job description.

## Tech stack
- Backend: Python 3, Flask
- Database: SQLite
- Frontend: HTML5, CSS3, Jinja2
- NLP / ML: scikit-learn (TF-IDF, cosine similarity)
- Resume parsing: pypdf, python-docx
- Security: Werkzeug password hashing, sessions

## Screenshots
![Home](screenshots/1_home.png)
![Jobs with match score](screenshots/4_jobs_with_match.png)
![Resume analyzer](screenshots/2_analyzer.png)

## Run locally
```
git clone https://github.com/YOUR-USERNAME/jobmatch-resume-analyzer.git
cd jobmatch-resume-analyzer
pip install -r requirements.txt
python app.py
```
Open http://127.0.0.1:5000. The database and sample jobs are created automatically.

## Demo logins
- Admin: admin@jobportal.com / admin123
- Recruiter: recruiter@demo.com / demo123
- Job seeker: sign up on the website. Use `sample/sample_resume.txt` to test.

## Project structure
```
app.py          routes and application logic
database.py     schema and sample data
analyzer.py     resume parsing and matching engine
templates/      HTML pages
static/         CSS
sample/         sample resume for testing
```

## Author
Rahul Pal, BCA, AKS University Satna
