<div align="center">

# Multilingual Medical Practice Web Platform

### *Symfony 7.3 (PHP 8.2) · Bilingual FR/EN Healthcare UX · Dockerized Stack · End-to-End CI/CD*

<p>
  <img src="https://img.shields.io/badge/Internship_Project_2025-0A1F44?style=flat-square&logo=symfony&logoColor=38BDF8" alt="Internship Project 2025" />
  <img src="https://img.shields.io/badge/PHP_8.2_%C2%B7_Symfony_7.3-0E2A5C?style=flat-square&logo=php&logoColor=38BDF8" alt="PHP 8.2 Symfony 7.3" />
  <img src="https://img.shields.io/badge/PostgreSQL_16_%C2%B7_Nginx-163A73?style=flat-square&logo=postgresql&logoColor=BAE6FD" alt="PostgreSQL 16 Nginx" />
  <img src="https://img.shields.io/badge/GitHub_Actions_CI%2FCD-163A73?style=flat-square&logo=githubactions&logoColor=BAE6FD" alt="GitHub Actions CI/CD" />
  <img src="https://img.shields.io/badge/Public_Showcase-EEF6FF?style=flat-square&logo=github&logoColor=0A1F44" alt="Public Showcase" />
</p>

<sub>Public engineering & domain showcase repository · Full source code is maintained privately.</sub>

</div>

<p align="center">
  <img src="https://raw.githubusercontent.com/ouissal-jouhari/ouissal-jouhari/main/assets/svg/divider.svg" alt="" width="100%" />
</p>

## 1. Domain Context & The Patient Experience Need

A medical clinic's digital presence is often a patient's very first point of contact with care providers. Yet many local healthcare websites suffer from fragmented information, lack of bilingual accessibility, weak form security, and fragile manual deployments.

Patients and clinic staff need:
* **Clear, multilingual access to care information** (`French / English`) covering medical specialties, care journeys, FAQs, and clinic equipment.
* **Trustworthy, secure digital contact channels** protected against spam, invalid inputs, and CSRF vulnerabilities.
* **Reliable, maintainable software delivery** so content and features can evolve safely without downtime.

---

## 2. How Modern Web & DevOps Engineering Address This Need

* **Robust Server-Side Architecture (Symfony 7.3 · PHP 8.2 · Twig):** Clean MVC separation, native internationalization (`Symfony Translation` with seamless `fr` / `en` switching across all routes), dynamic specialty pages (`general-care`, `cardiology`, `orthopedics`, `gastroenterology`, `neurology`, `pediatrics`), and secure server-side validation with CSRF protection and **Symfony Mailer**.
* **Responsive, Modern UI (Tailwind CSS v4 · Alpine.js · Stimulus / Turbo):** Lightweight interactivity (interactive FAQ, 3D about carousel, fast navigation) without bloated frontend complexity.
* **Production-Grade Containerization & Automated CI/CD:** Fully containerized via **Docker Compose** (PHP/Symfony, Nginx, PostgreSQL 16, Mailpit) and guarded by a 4-stage **GitHub Actions** pipeline:
  1. `backend-quality-and-tests`: Composer validation, PHP syntax checks, Symfony linters (`container`, `twig`, `yaml`), and **PHPUnit 11.5** tests.
  2. `frontend-build`: Webpack Encore & Tailwind CSS v4 production compilation.
  3. `docker-smoke-test`: Full stack container build and end-to-end HTTP route verification.
  4. `release-package`: Automated build and publication of the release archive on `main`.

<p align="center">
  <img src="https://raw.githubusercontent.com/ouissal-jouhari/ouissal-jouhari/main/assets/svg/divider.svg" alt="" width="100%" />
</p>

## 3. Architecture & Delivery Pipeline

```mermaid
flowchart LR
    U["Patients (FR / EN)"] -->|HTTP/S| NGX["Nginx Reverse Proxy"]
    NGX --> SYM["Symfony 7.3 / PHP 8.2<br/>Twig · Translation · CSRF · Mailer"]
    SYM --> DB[("PostgreSQL 16")]
    SYM --> MAIL["Symfony Mailer<br/>(Mailpit in Local Dev)"]
    FE["Webpack Encore · Tailwind v4<br/>Alpine.js · Stimulus / Turbo"] -.-> SYM
    CI["GitHub Actions CI/CD<br/>Linters · PHPUnit · Frontend Build · Docker Smoke Tests"] -.-> SYM
```

<p align="center">
  <img src="https://raw.githubusercontent.com/ouissal-jouhari/ouissal-jouhari/main/assets/svg/divider.svg" alt="" width="100%" />
</p>

## 4. Verified Technology Stack

<div align="center">
  <img src="https://skillicons.dev/icons?i=php,symfony,tailwind,postgres,nginx,docker,githubactions&theme=light" alt="Verified Tech Stack" height="40" />
</div>

| Layer | Technologies |
| :--- | :--- |
| **Backend** | PHP 8.2, Symfony 7.3, Twig, Symfony Mailer, Symfony Translation |
| **Frontend** | Tailwind CSS v4, Webpack Encore, Alpine.js, Stimulus / Turbo |
| **Database & Tooling** | PostgreSQL 16, pgAdmin 4, Mailpit |
| **Infrastructure & CI/CD** | Docker, Docker Compose, Nginx, PHPUnit 11.5, Symfony Linters, GitHub Actions |

---

## 5. Project Context & Repository Notice

* **Context:** First-Year Engineering **Internship Project 2025** — ENIAD Berkane, Morocco.
* **Source Code Availability:** This public repository documents the domain objectives, architectural layers, and automated CI/CD workflow. The full source code is maintained privately.

<p align="center">
  <a href="https://github.com/ouissal-jouhari">← Back to <strong>Ouissal Jouhari</strong>'s GitHub Profile</a>
</p>
