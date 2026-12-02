<div align="center">

<img src="assets/header.svg" width="100%" alt="Junior Gatsoundou, AI Engineer, Multi-Agent Systems and RegTech">

<a href="https://github.com/gatsoundoujuniior-netizen">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=500&size=20&duration=3000&pause=900&color=A78BFA&center=true&vCenter=true&width=640&lines=Building+multi-agent+systems+for+fintech+compliance;RAG+pipelines+that+cite+their+sources;Fraud+%26+AML+detection+that+holds+up+in+production;Open+to+a+6-month+internship+from+late+Jan+2027" alt="Typing animation">
</a>

<p>
  <a href="https://gatsoundoujuniior-netizen.github.io/portfolio-junior-gats/"><img src="https://img.shields.io/badge/Portfolio-0a0624?style=for-the-badge&logo=googlechrome&logoColor=A78BFA" alt="Portfolio"></a>
  <a href="https://www.linkedin.com/in/junior-stevy-gatsoundou"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"></a>
  <a href="mailto:gatsoundoujuniior@gmail.com"><img src="https://img.shields.io/badge/Email-a855f7?style=for-the-badge&logo=gmail&logoColor=white" alt="Email"></a>
  <img src="https://img.shields.io/badge/Open_to-Internship_·_Jan_2027-22d3ee?style=for-the-badge&labelColor=0a0624" alt="Open to internship from January 2027">
</p>

</div>

## 👤 About me

AI engineering student at **HESTIM** in Casablanca. I build **multi-agent systems, RAG pipelines and data foundations** that hold up in regulated settings: AML/KYC screening, fraud detection and recruitment automation.

> *"An agent you cannot audit is an agent you cannot ship."*

<table>
<tr>
<td align="center" width="25%"><h3>90.8%</h3><sub>recall on a PEP screening agent, 13 countries</sub></td>
<td align="center" width="25%"><h3>Top 13%</h3><sub>of 1,975 teams, Reply AI Challenge 2026</sub></td>
<td align="center" width="25%"><h3>8,485</h3><sub>golden records, 0 duplicates (SEC MDM)</sub></td>
<td align="center" width="25%"><h3>2</h3><sub>AI internships shipped in 2026</sub></td>
</tr>
</table>

## ⚙️ What I'm working on

- **[Autonomous trading agents](https://github.com/gatsoundoujuniior-netizen/autonomous-trading-agents):** a 24/7 trading platform I build and run on my own, born at the Alpaca AI hackathon: agents, a weekly retrained analyst, a Telegram bot and CI/CD deployment to a Linux server. No rule goes live before being replayed tick by tick, out of sample.
- **[Data governance for AI agents](https://github.com/gatsoundoujuniior-netizen/multi-agent-ai-governance):** team project. I built the Finance master data: one golden record per company from 3 SEC sources. Next step: a governance engine that answers ALLOW or DENY to every data request.
- **[Engine Health Monitoring](https://github.com/gatsoundoujuniior-netizen/engine-health-monitoring):** anomaly detection on aircraft engine data with an autoencoder and a VAE, industrialised with DVC, MLflow, FastAPI, Docker and Prometheus/Grafana.
- **[EV battery anomaly detection](https://github.com/gatsoundoujuniior-netizen/detection-anomalies-batteries-ve):** team engineering project. I own the unsupervised model and the MLOps side (MLflow, model registry, CI, Docker). Next step: data drift monitoring with Evidently.
- **Multimodal RAG** (publishing soon): text and image search across PDFs, exposed as a tool for a LangChain agent.
- **J-ONE:** voice interaction in French and English for a Unitree G1 humanoid robot, as a team. My research part: a [speech-to-text Transformer](https://github.com/gatsoundoujuniior-netizen/speech-to-text-transformer) built from scratch, now benchmarked against Whisper large-v3-turbo, the model the robot uses in production.

## 📂 Selected projects

| Project | What it does | Result |
|---|---|---|
| 📈 [autonomous-trading-agents](https://github.com/gatsoundoujuniior-netizen/autonomous-trading-agents) | Autonomous trading agents, from the Alpaca AI hackathon to a 24/7 production system: agents, weekly retrained analyst, Telegram bot, dashboard and CI/CD | ~1,650 automated tests; every rule replayed tick by tick with fees, out of sample and against a placebo before going live |
| 🛡️ [multi-agent-ai-governance](https://github.com/gatsoundoujuniior-netizen/multi-agent-ai-governance) | Master data management on public SEC data, catalogued in OpenMetadata | 8,485 golden records, 0 duplicates, country completeness from 49% to 98.8% |
| 🕵️ [REPLYAICHALLENGE](https://github.com/gatsoundoujuniior-netizen/REPLYAICHALLENGE) | Multi-agent fraud detection with a screener, a validator and a Chief Fraud Officer agent | Top 13% of 1,975 teams, €30,600 flagged on a $40 API budget |
| ✈️ [engine-health-monitoring](https://github.com/gatsoundoujuniior-netizen/engine-health-monitoring) | Aircraft engine health monitoring: an autoencoder learns normal behaviour, its reconstruction error flags degradation (MLOps pipeline in progress) | On NASA C-MAPSS, the score rises before failure on 15/15 unseen engines (Spearman −0.41 vs −0.31 for PCA) |
| 🔋 [detection-anomalies-batteries-ve](https://github.com/gatsoundoujuniior-netizen/detection-anomalies-batteries-ve) | Unsupervised anomaly detection on 16M real EV battery measurements with Isolation Forest, tracked in MLflow with a model registry, CI and Docker | 75% of subtle overheating caught vs 23% for fixed thresholds, 1.5% false alarms; the real degrading vehicle ranked 1st of 20 |
| 🎙️ [speech-to-text-transformer](https://github.com/gatsoundoujuniior-netizen/speech-to-text-transformer) | French speech recognition: a Transformer + CTC written from scratch in PyTorch, trained on 894 h | 43.3% test WER with 3.6M parameters, 70× faster than real time on CPU |
| 📄 [pdf-rag-assistant](https://github.com/gatsoundoujuniior-netizen/pdf-rag-assistant) | RAG over PDF documents with a Streamlit app, graded by an LLM judge on 20 questions | Groundedness 4.8/5, 5/5 correct refusals on out-of-document questions |

## 💼 Internships

- **ScreenEdge Africa, AML / RegTech:** PEP screening agent across 13 countries, 90.8% recall. The code is private.
- **Holokia, AI & Automation:** AI recruitment platform with CV scoring and meeting reports. The code is private.

## 🧰 Tech stack

<div align="center">

**Languages, ML & AI**

<img src="https://skillicons.dev/icons?i=py,pytorch,tensorflow,sklearn,anaconda&theme=dark" alt="Python, PyTorch, TensorFlow, scikit-learn, Anaconda">

<img src="https://img.shields.io/badge/LangChain-1C3C3C?style=for-the-badge&logo=langchain&logoColor=white" alt="LangChain">
<img src="https://img.shields.io/badge/LangGraph-1C3C3C?style=for-the-badge&logo=langgraph&logoColor=white" alt="LangGraph">
<img src="https://img.shields.io/badge/RAG-6366f1?style=for-the-badge&logo=databricks&logoColor=white" alt="RAG">
<img src="https://img.shields.io/badge/ChromaDB-FF6B6B?style=for-the-badge&logoColor=white" alt="ChromaDB">
<img src="https://img.shields.io/badge/Hugging_Face-FFD21E?style=for-the-badge&logo=huggingface&logoColor=black" alt="Hugging Face">
<img src="https://img.shields.io/badge/Claude-D97757?style=for-the-badge&logo=anthropic&logoColor=white" alt="Claude">
<img src="https://img.shields.io/badge/OpenAI-412991?style=for-the-badge&logo=openai&logoColor=white" alt="OpenAI">
<img src="https://img.shields.io/badge/Gemini-8E75B2?style=for-the-badge&logo=googlegemini&logoColor=white" alt="Gemini">
<img src="https://img.shields.io/badge/Groq-F55036?style=for-the-badge&logoColor=white" alt="Groq">

**Backend & data**

<img src="https://skillicons.dev/icons?i=fastapi,flask,postgres,supabase,react&theme=dark" alt="FastAPI, Flask, PostgreSQL, Supabase, React">

<img src="https://img.shields.io/badge/Streamlit-FF4B4B?style=for-the-badge&logo=streamlit&logoColor=white" alt="Streamlit">
<img src="https://img.shields.io/badge/Apache_Spark-E25A1C?style=for-the-badge&logo=apachespark&logoColor=white" alt="Apache Spark">
<img src="https://img.shields.io/badge/OpenMetadata-7147E8?style=for-the-badge&logoColor=white" alt="OpenMetadata">
<img src="https://img.shields.io/badge/Playwright-2EAD33?style=for-the-badge&logo=playwright&logoColor=white" alt="Playwright">
<img src="https://img.shields.io/badge/n8n-EA4B71?style=for-the-badge&logo=n8n&logoColor=white" alt="n8n">

**Cloud, DevOps & IoT**

<img src="https://skillicons.dev/icons?i=docker,githubactions,aws,linux,git,raspberrypi&theme=dark" alt="Docker, GitHub Actions, AWS, Linux, Git, Raspberry Pi">

<img src="https://img.shields.io/badge/MLflow-0194E2?style=for-the-badge&logo=mlflow&logoColor=white" alt="MLflow">
<img src="https://img.shields.io/badge/Grafana-F46800?style=for-the-badge&logo=grafana&logoColor=white" alt="Grafana">
<img src="https://img.shields.io/badge/InfluxDB-22ADF6?style=for-the-badge&logo=influxdb&logoColor=white" alt="InfluxDB">

</div>

## 🎓 Certifications

<p>
  <img src="https://img.shields.io/badge/Anthropic-AI_Fluency-D97757?style=flat-square&logo=anthropic&logoColor=white&labelColor=0a0624" alt="Anthropic AI Fluency">
  <img src="https://img.shields.io/badge/AWS_Academy-Cloud_Foundations-FF9900?style=flat-square&logo=amazonwebservices&logoColor=white&labelColor=0a0624" alt="AWS Academy Cloud Foundations">
  <img src="https://img.shields.io/badge/IBM-Data_Science_series-0F62FE?style=flat-square&logo=ibm&logoColor=white&labelColor=0a0624" alt="IBM Data Science">
  <img src="https://img.shields.io/badge/Google-Agile_Project_Management-4285F4?style=flat-square&logo=google&logoColor=white&labelColor=0a0624" alt="Google Agile Project Management"></p>

## 📊 GitHub activity

<div align="center">

<img src="https://streak-stats.demolab.com?user=gatsoundoujuniior-netizen&theme=transparent&hide_border=true&background=0A0624&ring=A855F7&fire=22D3EE&currStreakLabel=A78BFA&sideLabels=A09CB8&dates=A09CB8&currStreakNum=FFFFFF&sideNums=FFFFFF&stroke=1E1250" alt="GitHub streak" width="70%">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/gatsoundoujuniior-netizen/gatsoundoujuniior-netizen/output/snake-dark.svg">
  <img src="https://raw.githubusercontent.com/gatsoundoujuniior-netizen/gatsoundoujuniior-netizen/output/snake.svg" alt="Contribution snake animation" width="100%">
</picture>

</div>

<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:6366f1,100:a855f7&height=110&section=footer" width="100%" alt="">

</div>
