# Hi, I am Bernardino Lintang

I am a final year Data Science and Analytics student at NUS, graduating in 2027.

I build AI and data products. Most of my work sits between product, data and engineering. I like starting from a messy real problem, building something people can use, then checking if it actually works.

I have interned at IBM Consulting, HTX, CPF Board, Crayon Data and Superbank. I am looking for graduate roles from July 2027 in product management, product analytics and applied AI.

Portfolio: [bernardinolintang.com](https://bernardinolintang.com) · LinkedIn: [linkedin.com/in/bernardino-lintang](https://www.linkedin.com/in/bernardino-lintang/)

---

## What I Build

I like taking a problem that is still unclear, working out what the data and system need to look like, building a first version, and then testing it with real cases. If it does not work well, I would rather find out early and fix it.

Most of my projects are in these areas:

- Generative AI and LLM apps
- Retrieval-augmented generation (RAG)
- Machine learning mixed with LLMs
- Data engineering and analytics
- AI product engineering
- Checking quality, reliability and whether users can understand the output

I want the systems I build to be useful in practice, not just good in a demo. That means the answers should be based on real data, people should be able to understand them, and the system should keep working when the input is messy.

---

## Experience

### IBM Consulting
**Business Analyst Intern**
*Sep 2026 to Dec 2026 · Singapore*

- Worked on business analysis, requirements and user stories with stakeholders.
- Built an internal AI tool that turns meetings and transcripts into requirements, decisions, actions and user stories.

### Home Team Science and Technology Agency (HTX)
**Data Engineer Intern, AI Data Platform and Engineering**
*May 2026 to Aug 2026*

- Built document ingestion and retrieval pipelines for RAG, from taking in documents and splitting them into chunks to searching them and passing results to other services.
- Compared embedding models and worked on reliability, including how the system handles failed or repeated ingestion.

### CPF Board
**GenAI Product Development Intern**
*Jan 2026 to May 2026*

- Worked with product, analytics and engineering teams on a GenAI application used in production.
- Helped define how we checked the answers, including factual accuracy, policy compliance, response quality and user feedback, and used the weak cases to decide what to improve next.

### Crayon Data
**Artificial Intelligence Engineer Intern**
*Dec 2025 to Jan 2026*

- Built an LLM workflow that turned unstructured merchant offers into structured datasets that were ready to use.
- Added validation, regeneration, deduplication and consistency checks. This reduced manual processing effort by 70%+.

### Superbank
**Operations (Data Science) Intern**
*May 2025 to Aug 2025*

- Analysed 50M+ transaction records and built 200+ indicators in Python and Snowflake SQL for fraud and risk analysis, using behaviour, transaction, device and operating system signals.
- Reworked complex SQL into reusable modules and improved processing efficiency by about 40%, while looking into unusual customer patterns.

---

## Selected Projects and Competitions

### IntelliCompany AI, NUS Datathon 2026
**1st Place out of 86 teams · Team Lead and Full-Stack AI Developer**

A platform for comparing companies and asking questions about them, with the data shown behind the answers.

- Analysed 8,500+ companies using 20+ business and technology indicators.
- Used K-Prototypes clustering to group similar companies.
- Built views for comparing companies by location and against similar peers.
- Added an LLM analyst that answers questions in plain language using the data as evidence.
- Coordinated the data, backend, frontend, AI and visualisation work under competition deadlines.

**Stack:** Python · React · FastAPI · Llama 3.3 70B · K-Prototypes · Docker

---

### BlazeReport
**2nd Place out of 87 teams**

---

### SmartLogParser, Micron x AI Singapore National AI Student Challenge
**2nd Place out of 17 teams · AI and Full-Stack Developer**

Semiconductor tools produce logs in many different formats, and engineers cannot read them by hand at scale. SmartLogParser works out the format, parses the logs into one clean structure, and shows the results on a dashboard.

Live demo: [smart-log-parser.vercel.app](https://smart-log-parser.vercel.app)

- Built support for 7+ semiconductor log formats, with automated parsing, a common structure for the output, and an LLM fallback for cases the normal parser could not handle.
- Added deduplication, handling for failed records, comparison against known good runs, and checks for drift and regressions.
- Built it with React, TypeScript, FastAPI and PostgreSQL.

---

### Medical Insurance Cost Prediction, NUS Hackathon 2025
**Top 3 out of 40 teams · Machine Learning Lead**

- Compared regularised regression, Random Forest and XGBoost using cross-validation, with R² above 0.85.
- Used SHAP and Equalized Odds analysis to check whether the model was explainable and fair across groups.

---

### Recommendation System, NUS Datathon 2025
**Top 5 out of 75 teams · Machine Learning Developer**

- Built a system to rank advisors for clients and evaluated how well the rankings worked.
- Looked closely at the ranking mistakes, including false positives and false negatives, to see where the recommendations got worse.

---

## Independent Products

### CoverCraft

CoverCraft is an application pack builder. You save your experience once, then it helps turn a job description into a tailored resume and cover letter. It checks the claims in the documents against the evidence you saved, so it should not invent facts about you.

Live demo: [cover-letter-maker-one.vercel.app](https://cover-letter-maker-one.vercel.app)

### FlatFair

FlatFair helps first time HDB resale buyers check if a flat price looks fair and whether they can afford it. It uses official Singapore open data.

Live demo: [flatfair-nine.vercel.app](https://flatfair-nine.vercel.app)

### COE Compass

COE Compass forecasts Singapore COE premiums and explains the uncertainty in plain English, so buyers can plan instead of guessing.

### BiteLog

BiteLog is a Telegram bot for logging meals from a photo or a short message. It estimates calories and macros and tells you if you are in a deficit.

---

## How I Think About AI Systems

A few things I try to keep in mind when I build with AI:

- Give the model real context to work from. Do not just hope it already knows the answer.
- Decide what a good result looks like, and check quality before making the workflow bigger.
- Use normal software or traditional machine learning where they work better than an LLM.
- Make the output easy to understand, especially when someone has to act on it.
- Keep a human in the loop for important decisions. Automation should help people judge, not replace their judgment without checks.
- Treat reliability as part of the product. Validation, error handling and testing matter as much as the model.

---

## Tech Stack

### Languages

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-4479A1?style=flat-square&logo=mysql&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![R](https://img.shields.io/badge/R-276DC3?style=flat-square&logo=r&logoColor=white)
![Java](https://img.shields.io/badge/Java-ED8B00?style=flat-square&logo=openjdk&logoColor=white)

### AI / ML

![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=flat-square&logo=scikitlearn&logoColor=white)
![Milvus](https://img.shields.io/badge/Milvus-00A1EA?style=flat-square&logo=milvus&logoColor=white)
![LangChain](https://img.shields.io/badge/LangChain-1C3C3C?style=flat-square&logo=langchain&logoColor=white)
![Claude](https://img.shields.io/badge/Claude-D97757?style=flat-square&logo=anthropic&logoColor=white)

### Data

![Pandas](https://img.shields.io/badge/Pandas-150458?style=flat-square&logo=pandas&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?style=flat-square&logo=numpy&logoColor=white)
![Snowflake](https://img.shields.io/badge/Snowflake-29B5E8?style=flat-square&logo=snowflake&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![Tableau](https://img.shields.io/badge/Tableau-E97627?style=flat-square&logo=tableau&logoColor=white)

### Web and Infrastructure

![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB)
![Next.js](https://img.shields.io/badge/Next.js-000000?style=flat-square&logo=nextdotjs&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white)

---

## Currently Exploring

- Agentic AI and LLM workflows that can use tools
- AI evaluation and reliability
- Vector databases and retrieval systems
- Building AI products that people actually use
- Data infrastructure for AI applications

---

## Let's Connect

I am looking for graduate roles from July 2027 in product management, product analytics and applied AI.

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0077B5?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/bernardino-lintang/)
[![Portfolio](https://img.shields.io/badge/Portfolio-View_Projects-000000?style=for-the-badge&logo=vercel&logoColor=white)](https://bernardinolintang.com)
[![Email](https://img.shields.io/badge/Email-Contact_Me-D14836?style=for-the-badge&logo=gmail&logoColor=white)](mailto:lintangbernardino@gmail.com)
