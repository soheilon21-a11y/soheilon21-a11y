# Hi, I'm Soheil 👋
I'm a law graduate (LL.B) building privacy-first LegalTech with Python, FastAPI, Local LLMs, and Retrieval-Augmented Generation (RAG).

🔭 Recently shipped:

three privacy-first legal AI tools — live meeting companion, post-meeting analyzer, clause analyzer — all v1.0+, all local-first, all MIT.

## 🚀 My Products

🎙️ Live Meeting Legal Companion (Niyosh) — NEW

A local-first live meeting companion for legal professionals: real-time chunked transcription (faster-whisper), automatic observations during the meeting, batch speaker diarization (SpeechBrain ECAPA-TDNN), local Piper TTS read-aloud in EN + DE, and PDF export — fully offline in Docker with Ollama (Llama 3). Zero external requests.

Key Features

- 🎧 Live chunked transcription + auto-observations during the meeting
- 🗣️ Batch speaker diarization (SpeechBrain ECAPA-TDNN)
- 🔊 Local Piper TTS read-aloud — English + German
- 📄 PDF export; runs fully local in Docker (Ollama Llama 3, FastAPI)
- 🔒 Privacy-first: zero external requests, ungated models only
- ✅ 51 LexEval tests passing · Manual report-only fixture CI

🔗 Repository: 
https://github.com/soheilon21-a11y/live-meeting-legal-companion

🌐 Docs: 
https://soheilon21-a11y.github.io/live-meeting-legal-companion/                                                                                                    

### 🧪 Evaluation & Testing — LexEval

An experimental, report-only evaluation toolkit for Niyosh.

- 20 synthetic English and German test cases
- Fixture-based evaluation metrics and reporting
- Manual GitHub Actions workflow
- Automated upload of evaluation reports as workflow artifacts

The current baseline is uncalibrated. LexEval does not evaluate live model outputs or establish real-world model quality.

### 🧠 Post-Meeting Legal Analyzer (KARNAM)

A privacy-first LegalTech application for analyzing post-meeting legal
transcripts. Extracts obligations, risks, and action items with verbatim
citations from meeting transcripts and indexed reference contracts.
AI-proposed redlines require explicit human approval/rejection, and actions
are recorded in a tamper-evident, hash-chained audit trail.

Includes **LexEval CI**, a deterministic evaluation harness for testing
retrieval, citations, structured outputs, and prompt-injection robustness.

**Key Features**

- 🤖 Local AI inference with Ollama, llama3, and nomic-embed-text
- 🔎 RAG with Qdrant, structure-aware chunking, and token-budget utilities
- 🧪 LexEval CI with 60 synthetic English/German legal-meeting cases
- 📊 Retrieval Recall@k, citation integrity/support metrics, structured-output
  validation, failure taxonomy, and prompt-injection testing
- 🚦 Offline replay regression and required quality checks in GitHub Actions
- 🔐 No tokens or logins for daily use — actions attributed to the matter owner
- 📄 Professional PDF reports covering analysis and redline review
- 🛡️ Tamper-evident, hash-chained audit trail
- ✅ 449 tests passing, verified in GitHub Actions

🔗 Repository:
https://github.com/soheilon21-a11y/post-meeting-legal-analyzer

📚 LexEval documentation:
https://github.com/soheilon21-a11y/post-meeting-legal-analyzer/blob/main/docs/lexeval.md

**Open enhancement:** Improving paraphrase and multilingual claim matching for live evaluation is tracked in [repository Issues](https://github.com/soheilon21-a11y/post-meeting-legal-analyzer/issues).

### **Legal Clause Analyzer v1.0** (Namag)

A privacy-first LegalTech application for contract analysis using Local LLMs and Retrieval-Augmented Generation (RAG).

**Key Features**

- ✅ GDPR Readiness Assessment
- ✅ EU AI Act Compliance Assessment
- ✅ Local LLM Integration (Ollama + Llama 3)
- ✅ Retrieval-Augmented Generation (RAG)
- ✅ Professional PDF Reports
- ✅ Docker Support
- ✅ GitHub Actions CI

🔗 Repository:
https://github.com/soheilon21-a11y/Legal-Clause-Analyzer

🔗 Latest Release:
https://github.com/soheilon21-a11y/Legal-Clause-Analyzer/releases/tag/v1.0.0

🌱 **Currently learning:** Advanced LLM workflows, RAG systems, 
and AI agent architectures for legal applications.

👯 **Looking to collaborate on:** LegalTech projects, especially 
contract analysis, legal document automation, and AI for legal research.

💬 **Ask me about:** AI agent development, Python automation, 
LegalTech, or career transitions from Law to Tech.

📫 Connect with me

- LinkedIn: https://www.linkedin.com/in/soheil-onsori-72296113b
- Email: soheil.on21@gmail.com

---
**Background:** Years of experience in legal practice and operational management, now leveraging that domain knowledge to build practical AI solutions for LegalTech.



## 🌐 Socials:
[![LinkedIn](https://img.shields.io/badge/LinkedIn-%230077B5.svg?logo=linkedin&logoColor=white)](https://www.linkedin.com/in/soheil-onsori-72296113b) [![email](https://img.shields.io/badge/Email-D14836?logo=gmail&logoColor=white)](mailto:soheil.on21@gmail.com) 

## Tech Stack

### Core Language & Environment

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white)

### AI / LLM / RAG

![Ollama](https://img.shields.io/badge/Ollama-000000?style=for-the-badge&logo=ollama&logoColor=white)
![Qdrant](https://img.shields.io/badge/Qdrant-343A40?style=for-the-badge)
![RAG](https://img.shields.io/badge/RAG-343A40?style=for-the-badge)
![Scikit-learn](https://img.shields.io/badge/Scikit--Learn-F7931E?style=for-the-badge&logo=scikitlearn&logoColor=white)
![Model Evaluation](https://img.shields.io/badge/Model_Evaluation-343A40?style=for-the-badge)
![faster-whisper](https://img.shields.io/badge/faster--whisper-343A40?style=for-the-badge)
![SpeechBrain](https://img.shields.io/badge/SpeechBrain-343A40?style=for-the-badge)
![Piper TTS](https://img.shields.io/badge/Piper--TTS-343A40?style=for-the-badge)
![ChromaDB](https://img.shields.io/badge/ChromaDB-343A40?style=for-the-badge)

### Data Processing

![Pandas](https://img.shields.io/badge/Pandas-150458?style=for-the-badge&logo=pandas&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?style=for-the-badge&logo=numpy&logoColor=white)
![PyMuPDF](https://img.shields.io/badge/PyMuPDF-343A40?style=for-the-badge)
![Data Preprocessing](https://img.shields.io/badge/Data_Preprocessing-343A40?style=for-the-badge)

### MLOps & Deployment

![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=for-the-badge&logo=githubactions&logoColor=white)
![MLOps](https://img.shields.io/badge/MLOps-343A40?style=for-the-badge)
![Model Deployment](https://img.shields.io/badge/Model_Deployment-343A40?style=for-the-badge)

### Infrastructure / DevOps

![Git](https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white)
![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white)
![REST API](https://img.shields.io/badge/REST_API-343A40?style=for-the-badge)
![API Development](https://img.shields.io/badge/API_Development-343A40?style=for-the-badge)
![Portfolio](https://img.shields.io/badge/Portfolio-343A40?style=for-the-badge)
# 📊 GitHub Stats:
![](https://github-readme-stats.vercel.app/api?username=soheilon21-a11y&theme=dark&hide_border=false&include_all_commits=true&count_private=true)<br/>
![](https://nirzak-streak-stats.vercel.app/?user=soheilon21-a11y&theme=dark&hide_border=false)<br/>
![](https://github-readme-stats.vercel.app/api/top-langs/?username=soheilon21-a11y&theme=dark&hide_border=false&include_all_commits=true&count_private=true&layout=compact)


[![](https://visitcount.itsvg.in/api?id=soheilon21-a11y&icon=0&color=0)](https://visitcount.itsvg.in)

<!-- Proudly created with GPRM ( https://gprm.itsvg.in ) -->
