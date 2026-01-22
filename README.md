# Resume Analyzer and Skill Gap Recommendation System

## 📌 Project Overview
This project is an NLP-based Resume Analyzer that analyzes resumes and matches them with suitable job roles. It extracts skills from resumes, identifies missing skills based on job requirements, and provides personalized learning roadmaps, project suggestions, and useful learning resources. The system helps job seekers understand their skill gaps and improve career readiness.

---

## 🎯 Objectives
- Extract resume content from PDF files  
- Identify technical skills using NLP techniques  
- Match resumes with predefined job roles  
- Detect skill gaps between candidate profiles and job requirements  
- Provide learning roadmaps, project ideas, and resource links  

---

## 🛠️ Tech Stack
- **Language:** Python  
- **Framework:** Flask  
- **NLP Techniques:** Text preprocessing, keyword-based skill extraction, text matching  
- **Frontend:** HTML, CSS  
- **Libraries:** Flask, NLP libraries, PDF processing tools  

---

## 🧠 System Workflow
1. User uploads a resume in PDF format  
2. Resume text is extracted and preprocessed  
3. Skills are identified using NLP-based keyword matching  
4. Resume is matched with relevant job roles  
5. Skill gaps are detected  
6. Learning roadmap, projects, and resource links are generated  

---

## 📂 Project Structure
├── app.py
├── analyzer.py
├── resume_parser.py
├── skill_extractor.py
├── jd_extractor.py
├── job_roles.py
├── learning_roadmap.py
├── learning_links.py
├── project_recommender.py
├── roadmap_generator.py
├── templates/
├── uploads/
├── requirements.txt
└── README.md


📈 Future Scope
Integration of advanced NLP or ML models
Support for DOCX resume formats
Dynamic job description upload
Resume scoring and ranking
