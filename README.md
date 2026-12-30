# Hi, I am Bernardino Lintang

I am a final year Data Science and Analytics student at NUS, graduating in June 2027.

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

- Worked with business and technical stakeholders to understand requirements, look at existing workflows, and turn discussions into user stories, acceptance criteria and implementation notes.
- Built an internal AI Meeting Intelligence prototype with Next.js, MERaLiON, IBM watsonx and Cloudant. It turns meeting recordings and transcripts into structured requirements, decisions and follow up actions.
- Looked at how enterprise applications, APIs and event driven systems depend on each other, using graph based approaches to help with impact analysis and give AI development tools better context.
- Set up repeatable ways to test how reliable AI generated technical answers were, checked the findings against source material, and shared recommendations with stakeholders.

### Home Team Science and Technology Agency (HTX)
**Data Engineer Intern, AI Data Platform and Engineering**
*May 2026 to Aug 2026*

- Built Python data pipelines for enterprise RAG systems, covering document and image ingestion, chunking, embeddings, vector storage and retrieval.
- Connected the processing workflows to S3 compatible object storage, Docker and Kubernetes, so unstructured documents and images could be turned into searchable knowledge.
- Compared embedding and reranking models to see which retrieval setup worked better.
- Looked into ingestion failures, vector schema issues and service reliability problems, documented the root causes, and helped fix them.

### CPF Board
**GenAI Product Development Intern**
*Jan 2026 to May 2026*

- Built full stack GenAI features for a customer service training simulator using Next.js, FastAPI, PostgreSQL, pgvector and LangGraph.
- Built workflows for admins, trainers and trainees, including interactive conversation simulations, WebSocket communication, evaluation and feedback.
- Built automated LLM evaluation workflows to check factual accuracy, policy compliance and response quality in simulated customer service conversations.
- Worked with product and engineering teams to look into UX issues, API errors and inconsistent AI responses, and turn the findings into improvements for the training journey.

### Crayon Data
**Artificial Intelligence Engineer Intern**
*Dec 2025 to Jan 2026 · Chennai*

- Built an LLM assisted data ingestion workflow that turned unstructured merchant offers into standardised, structured datasets for downstream use.
- Added schema validation, mandatory field checks, deterministic IDs and deduplication to stop invalid or duplicate records.
- Added regeneration and exception handling so AI generated outputs could be corrected, checked and reused. This reduced manual processing effort by more than 70%.

### Superbank
**Operations (Data Science) Intern**
*May 2025 to Aug 2025 · Jakarta*

- Analysed transaction and behaviour data with Python and Snowflake SQL to find unusual customer activity and support fraud risk monitoring. The work covered 50M+ transaction records.
- Built 200+ fraud related indicators across transaction frequency, customer behaviour, device information and operating system inconsistencies.
- Reworked complex SQL into reusable modules and snapshot based workflows, improving processing efficiency by about 40% and making the analysis easier to repeat.
- Documented feature definitions and shared findings with data science and business stakeholders.

---

## Selected Projects and Competitions

### IntelliCompany AI, NUS Datathon 2026
**1st Place out of 86 teams · Team Lead and Full-Stack AI Developer**

A platform for comparing companies and asking questions about them, with the data shown behind the answers.

Live demo: [nus-datathon-2026.vercel.app](https://nus-datathon-2026.vercel.app)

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

### PathwaySG, SimplifyNext Agentic AI Hackathon 2026
**Top 40 out of 100 teams**

PathwaySG helps Singapore families work through school admissions and education pathways using official education data. I built a six stage journey covering discovery, understanding, comparison, planning, monitoring and replanning.

It started with 182 primary schools and now also covers 147 secondary schools, post-secondary options including 157 diplomas and 22 junior colleges, and 188 degree programmes.

Live demo: [pathwaysg.vercel.app](https://pathwaysg.vercel.app)

**Stack:** Next.js · TypeScript · SQLite · Groq · Firestore

---

### Careerlingo, LinkedIn Career Trailblazer Camp AI Hackathon
**Top 5 out of 14 teams · Team LingoLabs**

Careerlingo is a gamified career development app that turns broad career goals into daily 10 minute missions, with progress tracking and evidence of completed tasks that can go into a portfolio. I presented the product and contributed to building it with my team.

---

### Don't Get Played, SCOGA x NCADA Anti-Drug Jam 2026
**Top 8 out of 150+ participants · Team BOB**

Our team built Don't Get Played, an interactive arcade game to promote anti-drug awareness among Singapore youths. It uses mini-games, reflex based challenges and score based progression, and we demonstrated it to players at the showcase.

---

## Independent Products

### CoverCraft

CoverCraft is an application pack builder. You save your experience once, then it helps turn a job description into a tailored resume and cover letter. It checks the claims in the documents against the evidence you saved, so it should not invent facts about you.

Live demo: [cover-letter-maker-one.vercel.app](https://cover-letter-maker-one.vercel.app) · GitHub: [Cover-Letter-Maker](https://github.com/bernardinolintang/Cover-Letter-Maker)

### Orbit

Orbit is an AI photography assistant prototype. I co-founded it and worked on the product side. We did about 20 user interviews to understand what people struggle with when taking photos, then built a mobile prototype with real time composition and positioning guidance, visual overlays, haptic feedback and interactive camera controls.

**Stack:** Expo · React Native · TypeScript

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
