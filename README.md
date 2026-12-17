<h1 align="center">Hi, I'm Tanapon (Benny) 👋</h1>

<p align="center">
  Computer Science student at <b>Thammasat University</b> · AI inference optimization &amp; backend systems
</p>

<p align="center">
  <a href="mailto:T.Tanapon.B@gmail.com"><img src="https://img.shields.io/badge/Email-T.Tanapon.B%40gmail.com-D14836?style=flat&logo=gmail&logoColor=white" alt="Email"></a>
  <img src="https://img.shields.io/badge/IEEE%20Xplore-ICSEC%202025-00629B?style=flat&logo=ieee&logoColor=white" alt="Published at ICSEC 2025">
  <img src="https://img.shields.io/badge/ICPC%20Thailand-Bronze%20Medal-CD7F32?style=flat" alt="ICPC Thailand Bronze">
</p>

---

### About me

- 🎓 Third-year CS undergraduate at Thammasat University (Rangsit)
- ⚡ I make models run fast: ONNX Runtime, batching and multithreading, served from Go backends
- ☁️ I ship backends to AWS (EC2, ECS, CloudFront, CloudWatch) with Docker and GitHub Actions
- 🌏 Research and exchange programs in **China, Japan and Indonesia**
- 📄 Published at **ICSEC 2025** (IEEE Xplore)

### Featured work

| Project | What I did | Stack |
|---|---|---|
| **Fast cervical cell detection**<br><sub>Universitas YARSI, Indonesia · 2025</sub><br>[research](https://github.com/dr-benny/cervical-cell-detection-research) · [Go API](https://github.com/dr-benny/Platform-deploy-AI) | Two-stage YOLOv8n + DenseNet121 pipeline that labels cells normal or abnormal. Batching the classifier and a single-class detector cut 40 images from 60.0s to 14.9s; ONNX Runtime on 8 CPU threads got it to **7.0s (8.6× faster)**, on CPU only. Served by a Go API with a pool of ONNX sessions shared by goroutines: **2.5× the throughput** of a single session under a Locust load test, with zero failures. | PyTorch · Keras · ONNX · Go · Locust |
| **[Noise map platform](https://github.com/dr-benny/NoiseMap_tonkit)** · [workshop](https://github.com/dr-benny/NoiseMap_WorkShop)<br><sub>Sakura Science, Osaka Metropolitan University · 2025</sub> | Ingests per-minute IoT sensor readings and Noise-Planet data, computes LAeq and maps it on OpenStreetMap. Multi-year queries served from PostGIS materialized views. 3D/VR view for listener feedback. Presented at PRAGMA 41. | TypeScript · PostgreSQL/PostGIS · AWS ECS · GitHub Actions |
| **[Structural engineering data platform](https://github.com/dr-benny/PPP_Backend)**<br><sub>PPP, with Chulalongkorn University · 2025–now</sub> | Backend with a data model built on the OC4IDS open data standard, API tests, deployed on EC2 behind CloudFront and monitored with CloudWatch. | FastAPI · PostgreSQL · Docker · AWS |
| **[ECTI Association website](https://ecti-thailand.org)** | Bilingual site where staff publish news and events themselves. Strapi webhooks trigger on-demand revalidation so only changed pages rebuild. Lighthouse **98 mobile / 100 desktop**. | Next.js · Strapi · Cloudflare Workers |
| **[Self-hosted LLM assistant](https://github.com/dr-benny/homework-ai)**<br><sub>Personal · ongoing</sub> | Qwen3.6-35B-A3B self-hosted with vLLM on an NVIDIA Jetson AGX Orin. A LangChain agent with 14 tools manages my Nextcloud through chat in Open WebUI: tasks, files, notes and morning reminders in Talk. | vLLM · LangChain · FastAPI · Nextcloud |

### Urban AI at TONKIT Lab

Tools that turn street photos into data for urban heat and walkability research.

| Project | What it does | Stack |
|---|---|---|
| **[Urban Microclimate Analyzer](https://github.com/dr-benny/UCR_Backend)** · [frontend](https://github.com/dr-benny/ucr-front) | Extracts microclimate and walkability indicators from street-level images with AI vision. Batch jobs of up to 200 images run on a Celery worker pool with live WebSocket progress. AI engines are pluggable (Gemini, Claude), and repeated sampling with median or majority vote raises confidence. | FastAPI · Celery · Redis · Gemini |
| **[Heat survey segmentation API](https://github.com/dr-benny/segment_AI)** | Upload the photos of a walking route; Gemini Vision describes each one (shade, sky view, surface, path width, landmarks), and the route is cut into segments wherever the surroundings change, ready for heat-exposure analysis. Stateless: photos are resized in memory and dropped, and Gemini answers are cached so a repeated photo costs nothing. Tested in CI. | FastAPI · Gemini · Redis · GitHub Actions |
| **[Street View route downloader](https://github.com/dr-benny/streets_images)** | Pick a route on a map and pull Google Street View images along it. | Next.js · Flask |

### More projects

- **[Smart canteen recommender](https://github.com/dr-benny/cs242-backend)**: FastAPI + PostgreSQL backend that uses Gemini to suggest where to eat based on crowd, distance and trends

### Achievements

- 🥉 **ICPC Thailand National Contest 2026**: first solve of a problem at the national round; Sub-Regional Bronze Medal (12th of 45 teams, Central &amp; Western)
- 🥇 **Computer Programming Competition, 1st place**: Thammasat University, 2025
- 🇨🇳 **China–Thailand Young Scientists AI Innovation Exchange Camp**: one of 10 Thai students selected, Xiamen University, 2026
- 🏅 **70th Student Handicraft Fair, National Gold Medal**: Flutter + Firebase mobile app, 2022
- 🏁 **ICPC Regional**: represented Thammasat University CS at KMITL, 2025

### Publication

> T. Tachaanantakit, "Optimized YOLOv8 + DenseNet Pipeline for Fast Cervical Cell Detection," in *2025 International Conference on Software Engineering and Computer Science (ICSEC)*, Chiang Mai, Thailand, 2025. IEEE Xplore.

### Tech stack

**Languages**<br>
<img src="https://skillicons.dev/icons?i=go,python,c,cpp,java,ts,js,php,dart" alt="Languages">

**AI &amp; backend**<br>
<img src="https://skillicons.dev/icons?i=pytorch,fastapi,nodejs,express,spring" alt="AI and backend">

**Frontend**<br>
<img src="https://skillicons.dev/icons?i=react,nextjs,tailwind,bootstrap,flutter,html,css" alt="Frontend">

**Cloud, data &amp; tools**<br>
<img src="https://skillicons.dev/icons?i=aws,docker,githubactions,postgres,mysql,mongodb,firebase,cloudflare,debian,linux,vim,git" alt="Cloud, data and tools">
