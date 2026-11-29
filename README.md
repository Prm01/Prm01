<div align="center">

<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=26&pause=1200&color=F2C230&center=true&vCenter=true&width=720&lines=Hi%2C+I'm+Pramod+Yadav+%F0%9F%91%8B;I+built+Recura%2C+an+open-source+LLM+gateway;Software+engineer%3A+full+stack%2C+backend+and+AI;Open+to+full-time+roles+from+2027" alt="Hi, I'm Pramod Yadav. I built Recura, an open-source LLM gateway." />

**Software engineer · B.Tech Mathematics & Computing, RGIPT (2023–2027)**

I build complete products, from the screen to the API to the model: the interface, the backend, the database, the cloud deploy, and the layer that sits between apps and AI models.

[![Portfolio](https://img.shields.io/badge/Portfolio-0E3B2E?style=for-the-badge&logo=vercel&logoColor=F2C230)](https://my-personal-developer-portfolio.vercel.app/)
[![Recura](https://img.shields.io/badge/Recura-Live_demo-F2C230?style=for-the-badge&logo=go&logoColor=black)](http://recura-demo.ap-south-2.elasticbeanstalk.com)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/pramod-yadav-7810b5299/)
[![Email](https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=gmail&logoColor=white)](mailto:23mc3037@rgipt.ac.in)

</div>

---

## Recura: stop paying twice for the same question

<a href="https://github.com/Prm01/recura"><img src="https://raw.githubusercontent.com/Prm01/recura/main/docs/recura-banner.png" alt="Recura: stop paying twice for the same question. Open-source LLM gateway in Go." width="100%" /></a>

**Recura is an open-source LLM gateway written in Go.** It sits between an app and its AI providers. When users ask something that has already been answered, even in different words or in Hinglish, Recura returns the saved answer instead of paying for another model call.

| | |
| --- | --- |
| **Semantic cache** | Matches questions by meaning; repeats are answered in **~0.3 ms** |
| **Safe by design** | On a 2,000-request benchmark: **70.5% answered from cache, 0 wrong answers**. When unsure, it asks the model |
| **Privacy rules** | Prompts with OTPs, card numbers or UPI IDs are never cached; the cache is split per tenant |
| **Never down with one provider** | Circuit-breaker fallback across OpenAI, Claude, Gemini and OpenRouter |
| **Built for load** | Redis-backed rate limits per user; request coalescing halves model calls in a spike (268 → 134) |
| **Drop-in** | OpenAI-compatible API with streaming, Prometheus metrics and a Grafana dashboard |
| **Ships cleanly** | One binary, zero external Go dependencies, CI on GitHub Actions, deployed on AWS |

```mermaid
flowchart LR
  A[Your app] --> R{{Recura}}
  R -- "seen before? ~0.3 ms" --> C[(Semantic cache)]
  R -- "new question" --> P1[OpenAI / Claude]
  R -. "provider down: fallback" .-> P2[Gemini / OpenRouter]
  P1 --> R
  P2 --> R
```

[**Try the live demo**](http://recura-demo.ap-south-2.elasticbeanstalk.com) · [**Code**](https://github.com/Prm01/recura) · [**Watch the 1:45 demo**](https://github.com/Prm01/recura/blob/main/internal/server/static/media/recura-demo.mp4) · [**Design decisions**](https://github.com/Prm01/recura/blob/main/docs/ARCHITECTURE.md)

---

## More projects

| Project | What it does | Stack |
| --- | --- | --- |
| 🌡️ **[Rahat](https://github.com/Prm01/Rahat)** · [live](https://d17rx6mkixl5iz.cloudfront.net/) | Heat and flood early warning for all **290 Delhi wards**, refreshed every 15 minutes. Citizen reports, AI-drafted alerts in English and Hindi, a chat and voice assistant, an MCP server and Web Push. Built for Hackathon 2026. | FastAPI, PostgreSQL, Docker, AWS (Bedrock, Rekognition, S3, RDS, CloudFront) |
| 🏥 **[QuicMed](https://github.com/Prm01/Full-Stack-Project-)** · [live](https://full-stack-project-1-vau7.onrender.com/) | Doctor booking with patient, doctor and admin apps. **Race-free booking** (a test fires 50 simultaneous bookings at one slot: exactly 1 wins), live slots over Server-Sent Events, a doctors-near-you map with MongoDB `$geoNear`, busy-hour heatmaps and a symptom checker. | React, Node.js, Express, MongoDB, JWT, Razorpay, Vitest, GitHub Actions |
| 📜 **[BhoomiAI](https://smart-land-digitization.vercel.app/)** | Digitises handwritten Hindi and English land records: OCR plus an agentic verifier, **92% field accuracy**, from ~15 minutes to under 1 minute per record, with human review and an audit log. Smart India Hackathon. | Python, TrOCR, LangChain, FastAPI, React |
| 📊 **[Finance Dashboard UI](https://finance-dashboard-ui-1.onrender.com/)** | Responsive finance dashboard with charts, KPI summaries and a transaction log. | React, Tailwind |

---

## About me

- 🎓 B.Tech Mathematics & Computing at **RGIPT, Jais** (2023–2027), Merit-cum-Means scholar
- 💼 Intern at **Polluxa** (2026): Chrome extension that sends LinkedIn leads to the CRM in one click; Playwright automation that cut lead processing from 30 to 10 minutes
- 🌍 Open source: merged PRs in **Learning Unlimited** (ESP-Website) and **Neutralinojs**; I maintain **Recura**
- 🧩 500+ data structures and algorithms problems solved
- 🏆 Qualified **JEE Main & JEE Advanced** (top 2%) · Design Executive, GDSC RGIPT

## Currently

- 🔁 Growing **Recura**: issues, feedback and pull requests are welcome
- 🏗️ Going deeper into system design and distributed systems
- 🧠 Exploring agentic AI and LLM tool use
- 🎯 **Open to full-time software roles from 2027**: backend, full stack, AI and data

---

## Tech stack

| Area | Tools |
| --- | --- |
| Languages | Go, Python, JavaScript, C++, SQL |
| Backend | FastAPI, Node.js, Express, REST, Server-Sent Events |
| Data | PostgreSQL, MongoDB, Redis, MySQL |
| Frontend | React, Tailwind CSS (accessible by default: Lighthouse 100) |
| AI | LLM gateways and caching, embeddings, LangChain, TrOCR, Amazon Bedrock |
| Cloud and ops | AWS, Docker, GitHub Actions, Prometheus, Grafana, Linux |

<p>
<img src="https://skillicons.dev/icons?i=go,python,fastapi,cpp,js,nodejs,express,react,tailwind,postgres,mongodb,mysql,redis,aws,docker,prometheus,grafana,githubactions,git,linux" alt="Go, Python, FastAPI, C++, JavaScript, Node.js, Express, React, Tailwind, PostgreSQL, MongoDB, MySQL, Redis, AWS, Docker, Prometheus, Grafana, GitHub Actions, Git, Linux" />
</p>

---

## GitHub stats

<p align="center">
<img height="170" src="https://github-readme-stats.vercel.app/api?username=Prm01&show_icons=true&theme=tokyonight&hide_border=true" alt="GitHub stats for Prm01" />
<img height="170" src="https://github-readme-stats.vercel.app/api/top-langs/?username=Prm01&layout=compact&theme=tokyonight&hide_border=true" alt="Top languages for Prm01" />
</p>

<p align="center">
<img src="https://streak-stats.demolab.com?user=Prm01&theme=tokyonight&hide_border=true" alt="GitHub contribution streak for Prm01" />
</p>

---

<div align="center">

**Open to full-time software roles from 2027, internships and open-source collaboration.**

[Portfolio](https://my-personal-developer-portfolio.vercel.app/) · [LinkedIn](https://www.linkedin.com/in/pramod-yadav-7810b5299/) · [Email](mailto:23mc3037@rgipt.ac.in) · [Recura](https://github.com/Prm01/recura)

</div>
