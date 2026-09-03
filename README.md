# AI Resume Analyzer

An AI-powered full-stack web application that helps users optimize their resumes by comparing them against job descriptions and identifying improvement areas.

## Live Demo
🔗 Live App: https://yourresume.softr.app/
    
    Live Demonstration: https://drive.google.com/file/d/1H-ZJghKdHuoPpFHJMYdQ2CGKwSwZFBXM/view?usp=sharing

---

## Overview

AI Resume Analyzer allows users to:

- Create an account and access a personal dashboard
- Upload resumes in PDF format
- Paste job descriptions for target roles
- Compare resumes against job descriptions
- Get AI-generated analysis including:
  - Resume score
  - Detected skills
  - Missing skills
  - Improvement suggestions
- Save and review analysis history

The platform also includes an admin dashboard for managing users, resumes, and analyses.

---

## Features

### User Features
- User authentication (sign up / login)
- Personal dashboard
- Resume upload and storage
- Job description input
- Resume-job matching analysis
- Analysis history tracking
- View past uploaded resumes and results

### Admin Features
- Manage all users
- View uploaded resumes
- Access all job descriptions
- Manage analysis records

---

## Tech Stack

### Frontend
- Softr

### Backend / Database
- Airtable

### Authentication
- Softr User Authentication

### File Storage
- PDF Upload & Storage

### Deployment
- Hosted on Softr Cloud

---

## Database Schema

### Users
- User ID
- Name
- Email
- Role (User/Admin)

### Resumes
- Resume ID
- User ID
- PDF File
- Upload Date

### Job Descriptions
- JD ID
- User ID
- Job Description Text
- Created Date

### Analyses
- Analysis ID
- Resume ID
- Job Description ID
- Resume Score
- Detected Skills
- Missing Skills
- Suggestions
- Created Date

---

## Application Workflow

1. User signs up or logs in
2. Uploads resume (PDF)
3. Pastes job description
4. Creates analysis
5. Receives:
   - Resume score
   - Skills match analysis
   - Missing skills
   - Suggestions
6. Saves analysis to dashboard for future reference

---

## Project Structure

```bash
AI-Resume-Analyzer/
│
├── frontend/
│   └── Softr UI
│
├── backend/
│   └── Airtable Database
│
├── assets/
│   └── screenshots
│
└── README.md
```

---

## Screenshots

Add screenshots here before submission.

Example:
- Home Page
- Dashboard
- Resume Upload
- Analysis Results
- Admin Panel

---

## Future Improvements

- LLM-powered semantic analysis
- ATS compatibility score
- Keyword optimization suggestions
- Downloadable analysis report (PDF)
- Cover letter generator
- LinkedIn profile analysis

---

## Use Cases

- Students optimizing resumes for internships/jobs
- Professionals tailoring resumes for job applications
- Recruiters screening resume-job alignment

---

## Author

**Gursehaj Singh**

- LinkedIn: https://www.linkedin.com/in/gursehaj-singh03/
- GitHub: https://github.com/gursehaj2003

---

## Submission Notes

This project was built as part of the **Ethara AI Full-Stack Assessment** within a 24-hour development timeline.

The focus was on:
- Full-stack functionality
- User experience
- Resume analysis workflow
- Admin/user role management
- Deployment-ready solution

---
