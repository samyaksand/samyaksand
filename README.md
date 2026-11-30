<h1 align="center">Hey, I'm Samyak 👋</h1>
<h3 align="center">I build systems that decide: schedulers, pipelines and AI agents that know when <i>not</i> to guess.</h3>

<p align="center">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=500&size=20&pause=1200&color=2F81F7&center=true&vCenter=true&width=640&lines=LLM+inference+scheduling+%26+serving;KV-cache+pressure+%E2%86%92+tail+latency;Distributed+%26+event-driven+systems;Agentic+AI+with+hard+guardrails" alt="Typing animation of research interests" />
</p>

<p align="center">
  🤝 <b>Let's connect</b> → <a href="https://www.linkedin.com/in/samyak-sand/">linkedin.com/in/samyak-sand</a>
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/samyak-sand/"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white"/></a>
  <a href="https://scholar.google.com/citations?view_op=view_citation&hl=en&user=zZv7dEgAAAAJ&citation_for_view=zZv7dEgAAAAJ:u5HHmVD_uO8C"><img src="https://img.shields.io/badge/Google%20Scholar-4285F4?style=for-the-badge&logo=googlescholar&logoColor=white"/></a>
  <img src="https://img.shields.io/badge/Published-Springer%20J.%20Grid%20Computing-6f42c1?style=for-the-badge&logo=springer&logoColor=white"/>
  <a href="https://leetcode.com/u/alpha_777/"><img src="https://img.shields.io/badge/LeetCode-Knight%20%C2%B7%202010-FFA116?style=for-the-badge&logo=leetcode&logoColor=black"/></a>
  <a href="https://www.codechef.com/users/contextswtd"><img src="https://img.shields.io/badge/CodeChef%20CP-3%E2%98%85%20%C2%B7%201776-5B4638?style=for-the-badge&logo=codechef&logoColor=white"/></a>
  <a href="https://www.codechef.com/users/contextswtd?rating=dsa-monday"><img src="https://img.shields.io/badge/CodeChef%20DSA-2071-5B4638?style=for-the-badge&logo=codechef&logoColor=white"/></a>
  <img src="https://komarev.com/ghpvc/?username=samyaksand&style=for-the-badge&color=2F81F7&label=PROFILE+VIEWS"/>
</p>

<p align="center">
  <a href="#-whoami">whoami</a> ·
  <a href="#-systems-ive-built">systems</a> ·
  <a href="#%EF%B8%8F-stack">stack</a> ·
  <a href="#-achievements">achievements</a>
</p>

---

## 💻 whoami

```console
samyaksand@inference:~$ whoami
Samyak Sand: LLM systems & ML researcher

samyaksand@inference:~$ cat interests.txt
→ LLM inference scheduling & serving   (batching, KV cache, tail latency)
→ distributed & event-driven systems
→ agentic AI with hard guardrails

samyaksand@inference:~$ cat now.txt
▶ building ETL data pipelines   (PySpark · AWS Glue · S3 · Lambda → PostgreSQL)
▶ shipping agentic-AI solutions (LangGraph agents + MCP tool integrations)

samyaksand@inference:~$ ls ~/experience
agentic-ai/   # delivering agents from discovery to working deployment
ios/          # 2 yrs in production · Swift/SwiftUI · MVVM · HealthKit · MoEngage SDK · AWS
cloud/        # AWS Lambda, PostgreSQL, Redis

samyaksand@inference:~$ cat publications.bib
[published]   Springer · Journal of Grid Computing (2025)
              → edge-cluster pod scheduling + federated learning
[in review]   ACM/SPEC ICPE 2027 · learned CPU scheduling
              → double-blind review in progress 🔒
```

---

## 🧪 Systems I've built
<sub>Click any project to expand the architecture and results ▸</sub>

<details>
<summary><b>🔒 Learned CPU Scheduler</b> · ML-predicted runtimes beat classic schedulers · <i>ICPE 2027, under review</i></summary>
<br>

```console
samyaksand@inference:~$ cat research/learned-scheduler/README.md
cat: Permission denied (double-blind review in progress 🔒)

samyaksand@inference:~$ git log --oneline -1 research/learned-scheduler
a1b2c3d  ML predicts job runtimes; scheduler beats classic policies on real workloads

samyaksand@inference:~$ echo $ETA
details unlock after the review decision
```
</details>

<details>
<summary><b>⚡ LLM Serving Replay</b> · which signals actually cut LLM inference latency?</summary>
<br>

Trace-driven simulator replaying **19,366 real Azure LLM inference requests** against FCFS, prompt-length SJF, LAS and oracle SJF/SRPT.

```text
Azure LLM trace (19,366 requests)
        │
        ▼
 single-server simulator ──▶ FCFS · prompt-length SJF · LAS · oracle SJF/SRPT
        │
        ▼
 mean & p99 latency @ 70% / 90% load ──▶ vLLM check (T4 GPU, KV-cache pressure)
```

| policy @ ρ = 0.9 | mean | p99 | verdict |
|---|---:|---:|---|
| FCFS | 2.42 | 12.95 | baseline |
| Prompt-length SJF | 3.19 | 63.73 | ❌ worse than FCFS |
| Oracle SRPT | **1.20** | 20.49 | ✅ ~50% lower mean |

- Prompt and output length are nearly uncorrelated (**Spearman 0.07**)
- On **vLLM + T4 GPU**, shrinking the KV cache triggered preemptions that raised **p99 by 31%** while the mean barely moved

`Python` `vLLM` `Azure LLM trace` → [repo](https://github.com/samyaksand/llm-serving-replay)
</details>

<details>
<summary><b>💧 AquaOps</b> · event-driven, multi-objective water allocation under disruptions</summary>
<br>

```text
 operator ──scenario──▶ FastAPI ──▶ allocation engine (4 strategies)
                          │                 │
                    PostGIS · Redis    5-objective scoring ──▶ Pareto filter
                                                                    │
                                     WebSocket clients ◀── worker ◀── Kafka
```

- 7 disruption scenarios on a 13-node geospatial network
- Non-dominated trade-offs across equity, coverage and logistics efficiency
- Kafka is best-effort: if it goes down, the core keeps serving
- Docker, Helm, Kubernetes, Prometheus/Grafana and OpenTelemetry

`FastAPI` `PostGIS` `Kafka` `Redis` `WebSockets` `Kubernetes` → [repo](https://github.com/samyaksand/AquaOps)
</details>

<details>
<summary><b>🏥 OrganFlow</b> · policy engine + sandboxed LangGraph agent · <a href="https://organflow.samyaksand.com">live ↗</a></summary>
<br>

```text
 request ──▶ validate ──▶ JWT auth ──▶ policy engine ──▶ ALLOW ──▶ service ──▶ PostgreSQL
                                         │         └──▶ DENY (403)
                                         └──▶ audit log

 question ──▶ AI security gateway ──▶ LangGraph agent ──▶ read-only tools ──▶ cited answer
                    └──▶ blocked before any LLM call
```

- Transactional organ allocation: one pending request per organ, atomic approval
- RBAC/ABAC with revocable server-side sessions and per-endpoint rate limits
- The agent has **no raw SQL and no writes**, and every claim traces back to a tool result

`React` `Express` `PostgreSQL/Prisma` `LangGraph` → [live](https://organflow.samyaksand.com) · [repo](https://github.com/samyaksand/Organ-Donation-System)
</details>

<details>
<summary><b>🤟 SignBridge</b> · Indian Sign Language in the browser, $0/month to run · <a href="https://signbridge.samyaksand.com">live ↗</a></summary>
<br>

```text
 speech ──▶ browser speech-to-text ──▶ LLM reorders into ISL grammar ──▶ sign playback
 camera ──▶ MediaPipe hands ──▶ RandomForest + NumPy LSTM ──▶ recognized sign
```

- Born from my volunteering at the **Helen Keller Institute for Deaf & Deafblind, Mumbai**, where I learned sign language to talk with the students
- **500+ verified ISL signs**, checked against the official ISL dictionary
- **From-scratch NumPy LSTM** matching the reference model to within 4.77e-7
- Multi-provider LLM fallback routing, deployed on Cloudflare Workers

`Next.js` `MediaPipe` `NumPy` `TF.js` → [live](https://signbridge.samyaksand.com) · [repo](https://github.com/samyaksand/SignBridge)
</details>

<details>
<summary><b>🛡️ Anti-Cyber-Bullying</b> · HackVerse 2.0, top 30 nationally · <a href="https://anti-cyber-bullying.onrender.com/">live ↗</a></summary>
<br>

- Anonymous reporting with **hashed evidence** to detect tampering
- Real-time admin chat over Django Channels (WebSockets)

`Django` `Channels` `WebSockets` → [live](https://anti-cyber-bullying.onrender.com/) · [repo](https://github.com/samyaksand/Anti-Cyber-Bullying)
</details>

---

## 🛠️ Stack

<p><b>Systems & languages</b><br>
<img src="https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black"/>
<img src="https://img.shields.io/badge/Bash-4EAA25?style=flat-square&logo=gnubash&logoColor=white"/>
<img src="https://img.shields.io/badge/C++-00599C?style=flat-square&logo=cplusplus&logoColor=white"/>
<img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white"/>
<img src="https://img.shields.io/badge/Swift-F05138?style=flat-square&logo=swift&logoColor=white"/>
<img src="https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white"/>
</p>
<p><b>Infra & distributed</b><br>
<img src="https://img.shields.io/badge/Kubernetes-326CE5?style=flat-square&logo=kubernetes&logoColor=white"/>
<img src="https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white"/>
<img src="https://img.shields.io/badge/Terraform-7B42BC?style=flat-square&logo=terraform&logoColor=white"/>
<img src="https://img.shields.io/badge/Kafka-231F20?style=flat-square&logo=apachekafka&logoColor=white"/>
<img src="https://img.shields.io/badge/AWS-232F3E?style=flat-square&logo=amazonwebservices&logoColor=white"/>
<img src="https://img.shields.io/badge/GCP-4285F4?style=flat-square&logo=googlecloud&logoColor=white"/>
<img src="https://img.shields.io/badge/Prometheus-E6522C?style=flat-square&logo=prometheus&logoColor=white"/>
<img src="https://img.shields.io/badge/Grafana-F46800?style=flat-square&logo=grafana&logoColor=white"/>
</p>
<p><b>ML, AI & data</b><br>
<img src="https://img.shields.io/badge/vLLM-30A2FF?style=flat-square"/>
<img src="https://img.shields.io/badge/LangGraph-1C3C3C?style=flat-square&logo=langchain&logoColor=white"/>
<img src="https://img.shields.io/badge/MCP-000000?style=flat-square"/>
<img src="https://img.shields.io/badge/scikit--learn-F7931E?style=flat-square&logo=scikitlearn&logoColor=white"/>
<img src="https://img.shields.io/badge/PySpark-E25A1C?style=flat-square&logo=apachespark&logoColor=white"/>
<img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white"/>
<img src="https://img.shields.io/badge/Redis-DC382D?style=flat-square&logo=redis&logoColor=white"/>
</p>
<p><b>App & web</b><br>
<img src="https://img.shields.io/badge/SwiftUI-0D96F6?style=flat-square&logo=swift&logoColor=white"/>
<img src="https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white"/>
<img src="https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB"/>
<img src="https://img.shields.io/badge/Next.js-000000?style=flat-square&logo=nextdotjs&logoColor=white"/>
</p>

---

## 🏆 Achievements

```console
samyaksand@inference:~$ cat achievements.log
[✓] LeetCode Knight          2,010 · top 2.5% · rank 42 in contest 468
[✓] CodeChef                 global rank 54 · DSA 2,071
[✓] Google Hash Code 2021    top 5% of 128,410
[✓] Hacktoberfest 2021       7 merged PRs

samyaksand@inference:~$ echo $MOTTO
"I enjoy chasing interesting problems and seeing where they lead."
```

<p align="center"><sub>⭐ If something here made you curious, open an issue on any repo. I like talking shop.</sub></p>
