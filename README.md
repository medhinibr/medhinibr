<h1 align="center">

[![Typing SVG](https://readme-typing-svg.demolab.com?font=Arial&weight=500&size=24&duration=3500&pause=1000&color=F7A428&center=true&vCenter=true&width=560&lines=Hi%2C+I'm+Medhini;Cloud+and+DevOps+engineer+in+the+making;Containers%2C+CI%2FCD+and+Google+Cloud;Automate.+Deploy.+Monitor.)](https://git.io/typing-svg)

</h1>

<p align="center">
  Information Technology student from Koppa, Karnataka. I build applications, then build the pipelines, containers and checks that keep them running.
</p>

---

### What I am focused on

- Building automated CI/CD pipelines and containerized deployments
- Google Cloud: Compute Engine, Cloud Run, Cloud Functions, and going deeper into Kubernetes
- Reliability basics: health checks, restart policies, caching with fallbacks, load testing
- DevOps intern, automating build and deployment workflows for Flutter mobile apps

### How I ship software

This is the pipeline behind Vyamir, my weather intelligence platform.

```mermaid
flowchart LR
    A[Push to main] --> B[GitHub Actions]
    B --> C[flake8 lint]
    C --> D[pytest]
    D --> E[Render Blueprint<br/>builds Docker image]
    E --> F[Deploy to production]
    F --> G[Container health check<br/>every 30 seconds]
```

### DevOps practices, and where to see them

| Practice | Where to see it |
|---|---|
| CI that gates deployment (lint and tests before deploy) | [Vyamir](https://github.com/medhinibr/Vyamir): `.github/workflows/deploy.yml` |
| Multi-stage Docker builds | [Vyamir](https://github.com/medhinibr/Vyamir), [gitops-resilience-simulator](https://github.com/medhinibr/gitops-resilience-simulator) |
| Small production image (Alpine and Nginx) with base-image patching | [gitops-resilience-simulator](https://github.com/medhinibr/gitops-resilience-simulator): `Dockerfile` |
| Redis caching with an in-memory fallback | [Vyamir](https://github.com/medhinibr/Vyamir): `backend/cache.py` |
| Health checks and restart-on-failure policies | [Vyamir](https://github.com/medhinibr/Vyamir): `Dockerfile`, `render.yaml` |
| Load testing | [Vyamir](https://github.com/medhinibr/Vyamir): `locustfile.py` |
| Declarative infrastructure (Render Blueprints) | [Vyamir](https://github.com/medhinibr/Vyamir): `render.yaml` |
| Serverless deployment on Vercel | [Nivarya_Setu](https://github.com/medhinibr/Nivarya_Setu): `vercel.json` |
| Chaos engineering demo: random failure and self-healing simulation | [gitops-resilience-simulator](https://github.com/medhinibr/gitops-resilience-simulator) |

### Projects

<p>
  <a href="https://github.com/medhinibr/Vyamir"><img src="https://github-readme-stats.vercel.app/api/pin/?username=medhinibr&repo=Vyamir&hide_border=true" alt="Vyamir" /></a>
  <a href="https://github.com/medhinibr/gitops-resilience-simulator"><img src="https://github-readme-stats.vercel.app/api/pin/?username=medhinibr&repo=gitops-resilience-simulator&hide_border=true" alt="gitops-resilience-simulator" /></a>
</p>
<p>
  <a href="https://github.com/medhinibr/Nivarya_Setu"><img src="https://github-readme-stats.vercel.app/api/pin/?username=medhinibr&repo=Nivarya_Setu&hide_border=true" alt="Nivarya_Setu" /></a>
  <a href="https://github.com/medhinibr/Ed-Wise"><img src="https://github-readme-stats.vercel.app/api/pin/?username=medhinibr&repo=Ed-Wise&hide_border=true" alt="Ed-Wise" /></a>
</p>

### Toolbox

**Cloud and platforms**

![Google Cloud](https://img.shields.io/badge/GoogleCloud-%234285F4.svg?style=for-the-badge&logo=google-cloud&logoColor=white) ![Firebase](https://img.shields.io/badge/firebase-a08021?style=for-the-badge&logo=firebase&logoColor=ffcd34) ![Render](https://img.shields.io/badge/render-%2346E3B7.svg?style=for-the-badge&logo=render&logoColor=white) ![Vercel](https://img.shields.io/badge/vercel-%23000000.svg?style=for-the-badge&logo=vercel&logoColor=white)

**Containers and CI/CD**

![Docker](https://img.shields.io/badge/docker-%232496ED.svg?style=for-the-badge&logo=docker&logoColor=white) ![Kubernetes](https://img.shields.io/badge/kubernetes-%23326CE5.svg?style=for-the-badge&logo=kubernetes&logoColor=white) ![GitHub Actions](https://img.shields.io/badge/github%20actions-%232088FF.svg?style=for-the-badge&logo=githubactions&logoColor=white) ![Nginx](https://img.shields.io/badge/nginx-%23009639.svg?style=for-the-badge&logo=nginx&logoColor=white) ![Git](https://img.shields.io/badge/git-%23F05032.svg?style=for-the-badge&logo=git&logoColor=white)

**Languages, frameworks and data**

![Python](https://img.shields.io/badge/python-3776AB.svg?style=for-the-badge&logo=python&logoColor=white) ![JavaScript](https://img.shields.io/badge/javascript-%23F7DF1E.svg?style=for-the-badge&logo=javascript&logoColor=black) ![Dart](https://img.shields.io/badge/dart-%230175C2.svg?style=for-the-badge&logo=dart&logoColor=white) ![Flask](https://img.shields.io/badge/flask-%23000.svg?style=for-the-badge&logo=flask&logoColor=white) ![React](https://img.shields.io/badge/react-%2320232a.svg?style=for-the-badge&logo=react&logoColor=%2361DAFB) ![Flutter](https://img.shields.io/badge/flutter-%2302569B.svg?style=for-the-badge&logo=flutter&logoColor=white) ![Redis](https://img.shields.io/badge/redis-%23DD0031.svg?style=for-the-badge&logo=redis&logoColor=white) ![PostgreSQL](https://img.shields.io/badge/postgres-%23316192.svg?style=for-the-badge&logo=postgresql&logoColor=white) ![MySQL](https://img.shields.io/badge/mysql-4479A1.svg?style=for-the-badge&logo=mysql&logoColor=white)

### Beyond the terminal

Bharatanatyam and Carnatic music keep me balanced. I also run Berukodige Farm, a plant nursery where I am building a tech product for nursery management, and share what we learn on our YouTube channel, Farmerly Note on Flowers.

### Let's connect

I am looking for entry-level Cloud and DevOps opportunities and happy to talk shop.

<a href="https://www.linkedin.com/in/br-medhini/" target="_blank"><img src="https://img.shields.io/badge/linkedin-%231E77B5.svg?&style=for-the-badge&logo=linkedin&logoColor=white" alt="linkedin" /></a>
<a href="https://medhini-portfolio.vercel.app/" target="_blank"><img src="https://img.shields.io/badge/portfolio-%23121011.svg?&style=for-the-badge&logo=vercel&logoColor=white" alt="portfolio" /></a>
<a href="https://medium.com/@medhinibr" target="_blank"><img src="https://img.shields.io/badge/medium-%23292929.svg?&style=for-the-badge&logo=medium&logoColor=white" alt="medium" /></a>
<a href="mailto:brmedhini@gmail.com" target="_blank"><img src="https://img.shields.io/static/v1?message=Gmail&logo=gmail&label=&color=D14836&logoColor=white&labelColor=&style=for-the-badge" height="28" alt="gmail" /></a>
<a href="https://www.hackerrank.com/profile/medhinibr" target="_blank"><img src="https://img.shields.io/static/v1?message=HackerRank&logo=hackerrank&label=&color=2EC866&logoColor=white&labelColor=&style=for-the-badge" height="28" alt="hackerrank" /></a>
<a href="https://linktr.ee/brmedhini" target="_blank"><img src="https://img.shields.io/static/v1?message=Linktree&logo=linktree&label=&color=1de9b6&logoColor=white&labelColor=&style=for-the-badge" height="28" alt="linktree" /></a>
