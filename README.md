# Job Recommendation System

This project is a resume-based job recommendation system built with Python, Tkinter, and machine learning.

The application reads a resume, extracts skills, predicts a suitable job role, recommends matching jobs, and shows missing skills for each recommended role.

## Project Structure

```text
Job-Recommendation-System/
  README.md
  requirements.txt
  .gitignore
  code/
    app.py
    classifier.py
    recommender.py
    resume_parser.py
    skill_extractor.py
  dataset/
    dataset.csv
  
```

## Features

- Upload PDF or DOCX resumes
- Extract resume text
- Detect technical and soft skills
- Recommend jobs using TF-IDF and cosine similarity
- Predict the closest matching job role
- Show missing skills for recommended jobs

## Setup

Install the required Python packages:

```bash
pip install -r requirements.txt
```

Run the application:

```bash
python code/app.py
```

## Dataset

The job dataset is stored in `dataset/dataset.csv`.

It contains:

- Job Title
- Skills
- Job Description
- Job Role

## How It Works

1. The user uploads a resume through the Tkinter GUI.
2. The resume text is extracted from PDF or DOCX format.
3. Skills are matched against a predefined skill list.
4. Job descriptions are converted into TF-IDF vectors.
5. Cosine similarity is used to recommend the most relevant jobs.
6. Missing skills are shown by comparing resume skills with job requirements.

## Tech Stack

- Python
- Tkinter
- Pandas
- Scikit-learn
- PyPDF2
- python-docx
