# 👨‍💻 Backend & AI Engineer \| DevOps & Cloud Enthusiast

Hi, I'm **Naman Arora** 👋

I'm a Software Engineer focused on building **backend systems,
AI-powered developer tools, and reliable cloud deployments**.

I enjoy working on asynchronous processing, containerized applications,
retrieval-augmented generation (RAG), and automated infrastructure.

### 🚀 What I'm interested in

-   ⚙️ Building reliable backend services and distributed processing
    workflows
-   🤖 Developing AI-powered tools with LLMs and retrieval-augmented
    generation
-   ☁️ Automating cloud infrastructure and application deployments
-   🐧 Working with Linux, Docker, and containerized environments
-   📈 Improving application reliability through testing, load testing,
    and deployment safeguards

------------------------------------------------------------------------

# 🛠️ Technical Skills

### 💻 Languages

![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![C++](https://img.shields.io/badge/C++-00599C?style=for-the-badge&logo=cplusplus&logoColor=white)

### 🌐 Backend Development

![Node.js](https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=nodedotjs&logoColor=white)
![Express.js](https://img.shields.io/badge/Express.js-000000?style=for-the-badge&logo=express&logoColor=white)
![Fastify](https://img.shields.io/badge/Fastify-000000?style=for-the-badge&logo=fastify&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white)
![JWT](https://img.shields.io/badge/JWT-000000?style=for-the-badge&logo=jsonwebtokens&logoColor=white)

### 🤖 AI & LLM

![LangChain](https://img.shields.io/badge/LangChain-1C3C3C?style=for-the-badge&logo=langchain&logoColor=white)
![Google
Gemini](https://img.shields.io/badge/Google%20Gemini-8E75B2?style=for-the-badge&logo=googlegemini&logoColor=white)
![Pinecone](https://img.shields.io/badge/Pinecone-000000?style=for-the-badge&logo=pinecone&logoColor=white)
![RAG](https://img.shields.io/badge/RAG-4455AA?style=for-the-badge)

### 🗄️ Databases & Queues

![PostgreSQL](https://img.shields.io/badge/PostgreSQL-316192?style=for-the-badge&logo=postgresql&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-D82C20?style=for-the-badge&logo=redis&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-003B57?style=for-the-badge&logo=sqlite&logoColor=white)
![BullMQ](https://img.shields.io/badge/BullMQ-CB3837?style=for-the-badge)

### ☁️ DevOps & Cloud

![AWS](https://img.shields.io/badge/AWS-232F3E?style=for-the-badge&logo=amazonaws&logoColor=white)
![Terraform](https://img.shields.io/badge/Terraform-7B42BC?style=for-the-badge&logo=terraform&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![Docker
Compose](https://img.shields.io/badge/Docker%20Compose-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![GitHub
Actions](https://img.shields.io/badge/GitHub%20Actions-2088FF?style=for-the-badge&logo=githubactions&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=for-the-badge&logo=linux&logoColor=black)
![AWS
ECS](https://img.shields.io/badge/Amazon%20ECS%20Fargate-FF9900?style=for-the-badge&logo=amazonecs&logoColor=white)
![Amazon
ECR](https://img.shields.io/badge/Amazon%20ECR-FF9900?style=for-the-badge&logo=amazonecr&logoColor=white)

### 🧪 Testing

![Vitest](https://img.shields.io/badge/Vitest-6E9F18?style=for-the-badge&logo=vitest&logoColor=white)
![k6](https://img.shields.io/badge/k6-7D64FF?style=for-the-badge&logo=k6&logoColor=white)

------------------------------------------------------------------------

# 🏗️ Featured Projects

## 👨‍⚖️ Online Judge Platform

`<img src="https://raw.githubusercontent.com/naman22a/oj/refs/heads/master/docs/oj.png" alt="Online Judge architecture diagram" height="150" width="300" />`{=html}

🔗 **Repository:** https://github.com/naman22a/oj\
🔗 **Live Demo:** https://judge.namanarora.xyz/

A LeetCode-style online judge supporting C++, Java, Python, and
JavaScript, with asynchronous submission processing and isolated
Docker-based code execution.

**Tech Stack**

TypeScript · Fastify · PostgreSQL · MikroORM · Redis · BullMQ · Docker ·
Docker Compose · GitHub Actions

**Highlights**

-   Built a backend-driven online judge with separate API and background
    worker processes for asynchronous submission processing.
-   Implemented an isolated Docker-based execution pipeline with
    execution time and memory limits, handling compilation errors,
    runtime errors, and verdicts.
-   Deployed the API, worker, PostgreSQL, and Redis using Docker Compose
    with health checks, persistent volumes, and migration-driven
    database initialization.
-   Load-tested the submission API with **500 concurrent virtual
    users**, sustaining **530+ requests/sec**, with **100% HTTP success
    rate** and **1.11s P95 latency** over a 5-minute test.

------------------------------------------------------------------------

## 📚 DevDocs AI

A RAG-based documentation assistant that answers questions using
ingested technical documentation and provides source citations.

**Tech Stack**

Python · FastAPI · LangChain · Google Gemini · Pinecone · React ·
TypeScript

**Highlights**

-   Built a documentation assistant using retrieval-augmented generation
    (RAG) for document-grounded question answering.
-   Engineered PDF and Markdown ingestion pipelines with semantic
    retrieval and metadata-based filtering.
-   Generated context-grounded responses with source citations.

------------------------------------------------------------------------

## 🔵🟢 AWS Blue-Green Deployment

`<img src="https://raw.githubusercontent.com/naman22a/blue-green-deployment-on-aws/master/docs/images/01-architecture.png" alt="AWS blue-green deployment architecture" height="150" width="300" />`{=html}

🔗 **Repository:**
https://github.com/naman22a/blue-green-deployment-on-aws

An automated blue-green deployment setup for an application on Amazon
ECS Fargate, using Terraform and GitHub Actions to provision
infrastructure and manage releases.

**Tech Stack**

Terraform · AWS ECS Fargate · AWS ECR · Application Load Balancer ·
GitHub Actions · AWS OIDC · CloudWatch

**Highlights**

-   Provisioned **10+ AWS infrastructure resource configurations** using
    Terraform, deploying dual ECS Fargate environments behind an
    Application Load Balancer.
-   Automated image builds and publishing to ECR, deployment, and smoke
    testing through GitHub Actions with AWS OIDC.
-   Implemented pre-cutover health validation, ECS deployment
    circuit-breaker rollback, manual production approval, and a rollback
    workflow.
-   Configured **3 CloudWatch alarms** for ALB 5xx errors and unhealthy
    targets.

------------------------------------------------------------------------

# 💼 Experience

**Backend Developer Intern --- R2C.AI**\
*Jul 2026 -- Present*

-   Designed and maintained automated CI/CD pipelines using GitHub
    Actions and self-hosted Linux runners.
-   Contributed to Backend-for-Frontend (BFF) development using
    TypeScript, Node.js, and Express.js.
-   Managed Linux-based application servers, troubleshooting crashes and
    unexpected restarts, and performing service recovery.

**Software Development Intern --- Airtel Payments Bank**\
*Sep 2025 -- Nov 2025*

-   Built 5 responsive frontend interfaces for a live banking platform
    from Figma designs using HTML, CSS, and JavaScript.

------------------------------------------------------------------------

# 📬 Connect With Me

::: {align="center"}
`<a href="https://www.linkedin.com/in/naman22a">`{=html}
`<img src="https://img.shields.io/badge/LinkedIn-%230077B5.svg?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"/>`{=html}
`</a>`{=html} `<a href="https://github.com/naman22a">`{=html}
`<img src="https://img.shields.io/badge/GitHub-181717.svg?style=for-the-badge&logo=github&logoColor=white" alt="GitHub"/>`{=html}
`</a>`{=html} `<a href="mailto:namanarora1022@gmail.com">`{=html}
`<img src="https://img.shields.io/badge/Gmail-D14836?style=for-the-badge&logo=gmail&logoColor=white" alt="Email"/>`{=html}
`</a>`{=html} `<a href="https://namanarora.xyz">`{=html}
`<img src="https://img.shields.io/badge/Portfolio-000000?style=for-the-badge" alt="Portfolio"/>`{=html}
`</a>`{=html}
:::

------------------------------------------------------------------------

⭐ *I enjoy building reliable backend systems, practical AI tools, and
automated cloud infrastructure.*
