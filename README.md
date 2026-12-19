<img src="assets/khizar.png" width="100%" alt="Muhammad Khizar Sheikh — Software Engineer · Python, Backend Engineering and Applied AI" />

<p align="center">
  <strong>Karachi, Pakistan</strong> &nbsp; · &nbsp; Open to Python backend and applied AI roles
</p>

I’m Khizar. I build Python backends for online stores and AI applications that process audio, video, and text. I started in embedded software at **KRC Total Solutions**, writing C++ for ESP32 controllers that exchange sensor readings and commands over MQTT.

> **What happens if the same message arrives twice?**
>
> It’s a familiar problem in connected devices. In Velour, it determines whether a customer gets one order or two.

<p align="center">
  <a href="#backend-and-ai">Backend &amp; AI</a> &nbsp; / &nbsp;
  <a href="#public-python-code">Public Python code</a> &nbsp; / &nbsp;
  <a href="#more-projects">More projects</a> &nbsp; / &nbsp;
  <a href="#background">Background</a>
</p>

## Backend and AI

### Velour · E-commerce backend
`Python` `Flask` `PostgreSQL` `SQLAlchemy` `Redis` `Celery`

If a shopper loses their connection and retries checkout, Velour uses an idempotency key to find the original order. A regression test submits checkout twice and checks for the same order ID in both responses and a single row in the database.

<img src="assets/checkout.png" width="100%" alt="The first checkout creates an order. A retry with the same key returns that order. Two requests, one order." />

The payment service also checks for duplicate webhooks and tracks partial refunds. I’m currently finalizing Velour.

### M-IAS · AI Interview Analytics System
`Python` `FastAPI` `OpenCV` `Whisper` `NLP` `WebSockets`

M-IAS turns recorded interviews into searchable transcripts and synchronized timelines for human review. The FastAPI backend handles media uploads, coordinates background analysis, and generates PDF reports.

<img src="assets/timeline.png" width="100%" alt="Example timeline with three five-second audio and video windows aligned to one fifteen-second language window." />

The pipeline aligns audio, video, and language by how much their time windows overlap. For example, a 15-second transcript segment can span three five-second audio windows. When language data is missing, the system recalculates the weights using the available signals.

### Nexora · Multi-tenant ERP
`TypeScript` `NestJS` `PostgreSQL` `Redis` `BullMQ`

Nexora records a sale, updates stock, and posts the accounting entries in a single database transaction. The API scopes access by organization and role.

<sub>Velour, M-IAS, and Nexora are private. You can read the source for my two Python utilities below.</sub>

## Public Python code

| Project | What you can inspect |
| :--- | :--- |
| **[Data Sweeper](https://github.com/KhizarSheikh2/Data-Sweeper)** | [Streamlit and pandas](https://github.com/KhizarSheikh2/Data-Sweeper/blob/main/app.py) for cleaning CSV and Excel files, selecting columns, and exporting results in memory. |
| **[Universal Unit Converter](https://github.com/KhizarSheikh2/Universal-Unit-Converter)** | [Python conversion functions](https://github.com/KhizarSheikh2/Universal-Unit-Converter/blob/main/unit-converter.py) that use Pint for measurements and forex-python for exchange rates. |

## More projects

| Project | Engineering focus |
| :--- | :--- |
| **ShopLux** | Stripe checkout, refunds, and live customer support with Express, MongoDB, and Socket.IO. |
| **SpendSense** | A Flutter app that models how a purchase affects upcoming bills and savings, with encrypted local storage. |
| **Autocore** | Offline vehicle maintenance logs and expense tracking with Flutter, SQLite, and Supabase. |
| **SmartTime** | Our group final-year project at SSUET. We used React Native, Expo, and Firebase to help families balance screen time with offline activities. |
| **LuxeLeather** | A Node.js and MongoDB storefront with order tracking, loyalty rewards, and automated marketing. |

Once I finish **Velour**, I’ll resume work on **DevStack** and **LuxeLeather**.

## Tools I use

- **Backend** · Python, FastAPI, Flask, SQLAlchemy, Pydantic, Celery, pytest
- **Data and AI** · PostgreSQL, Redis, pandas, OpenCV, speech recognition, NLP
- **Infrastructure** · Docker, Linux, GitHub Actions, AWS IoT, MQTT

## Background

**BS Computer Science** · Sir Syed University of Engineering & Technology, Karachi

- **HEC National Skill Competency Test** · 82.7th percentile · 58/100 · 6 April 2026
- **CCNA: Introduction to Networks** · Cisco Networking Academy course completed through Aligarh Institute of Technology · 13 January 2025

---

<p align="center">
  <a href="https://github.com/KhizarSheikh2?tab=repositories"><strong>Browse my public repositories ↗</strong></a>
</p>
