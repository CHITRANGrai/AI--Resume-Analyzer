# 🔍 AI Resume Analyzer

An AI-powered resume analyzer that uses natural language processing to evaluate resumes and give feedback to job applicants.

> **Credit:** This project is based on the open-source
> [AI-Resume-Analyzer](https://github.com/bhaveshk22/AI-Resume-Analyzer) by **Bhavesh Kabdwal**
> ([@bhaveshk22](https://github.com/bhaveshk22)). The original design and code are his.
> This repository is a copy used for learning and customisation. Please see the original repository for the
> author's licence terms and latest version.

## Screenshots

![Screenshot 1](Screenshot1.jpg)

![Screenshot 2](Screenshot2.jpg)

## Features

- Evaluates the content of resumes for relevance to specific job positions
- Provides personalized feedback and suggestions for improvements
- Uses Streamlit for web application development
- Uses NLP techniques to assess various sections of the resume, like skills, hobbies, and work experience and provide a *Resume Score*
- Recommends related skills to add to the resume based on the job position
- Recommends YouTube videos and online courses to learn and upgrade skills



## Lessons Learned

- PDF parsing can be complex and may require multiple libraries.
- Connecting SQL and Python requires careful consideration of database schema and query design.
- Extracting data from PDFs can be challenging and may require additional preprocessing steps
- Recommending skills, videos, and lectures requires a deep understanding of the user's needs and interests.

## Getting Started

Install dependencies (the pinned `spacy==2.3.5` needs an older Python, around 3.7 to 3.8):

```bash
pip install -r requirements.txt
```

The app stores results in a MySQL database named `cv`. Set your own connection details instead of editing the code:

```bash
export DB_HOST=localhost DB_USER=root DB_PASSWORD=your_password DB_NAME=cv
```

Start the app:

```bash
streamlit run App.py
```

## Authors

- Original author: [@bhaveshk22](https://github.com/bhaveshk22) (Bhavesh Kabdwal)
- Copied and maintained for learning by [@CHITRANGrai](https://github.com/CHITRANGrai)
