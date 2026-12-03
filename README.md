<p align="center">
  <img src="docs/assets/wavetex-banner.png" alt="Wavetex — Technology in Motion." width="100%">
</p>

<br>

<h3 align="center">African-founded. Globally focused.</h3>

<p align="center">
  Wavetex is a technology and innovation company that designs, builds and operates<br>
  digital solutions for businesses, institutions and individuals around the world.
</p>

<p align="center">
  <img alt="Status" src="https://img.shields.io/badge/status-in%20development-F1B83F?style=flat-square&labelColor=061329">
  <img alt="Frontend" src="https://img.shields.io/badge/frontend-React%20%2B%20Vite-087EF5?style=flat-square&labelColor=061329">
  <img alt="Backend" src="https://img.shields.io/badge/backend-FastAPI-18C9C5?style=flat-square&labelColor=061329">
  <img alt="Database" src="https://img.shields.io/badge/database-PostgreSQL-087EF5?style=flat-square&labelColor=061329">
</p>

<p align="center">
  <a href="#about-wavetex">About</a> &nbsp;·&nbsp;
  <a href="#what-we-do">What we do</a> &nbsp;·&nbsp;
  <a href="#about-this-repository">This repository</a> &nbsp;·&nbsp;
  <a href="#getting-started">Getting started</a> &nbsp;·&nbsp;
  <a href="#roadmap">Roadmap</a>
</p>

<br>

---

## About Wavetex

Wavetex builds technology that solves real problems. Our work spans software engineering, artificial intelligence, automation and digital infrastructure.

We were founded in Africa and work for a global market. Our aim is to become a globally recognized technology company that shapes the future through intelligent, reliable and accessible technology.

**Our mission** is to engineer innovative technology that empowers businesses, connects communities and accelerates digital progress.

**Our values** are innovation, excellence, integrity, collaboration, impact and adaptability.

<br>

---

## What we do

Wavetex offers six areas of capability.

| Capability | What it covers |
|---|---|
| **Software Engineering** | Custom software, web and mobile applications, APIs, SaaS platforms and enterprise systems |
| **AI & Automation** | AI-powered systems, intelligent assistants, machine learning and workflow automation |
| **Cloud & Infrastructure** | Cloud deployment, hosting, DevOps, networking and infrastructure management |
| **UI/UX & Digital Design** | User interface and product design, branding and digital experiences |
| **IT & Cybersecurity** | Cybersecurity and IT support for the systems we build and manage |
| **Digital Transformation** | Helping organizations move their operations onto digital foundations |

Beyond client work, Wavetex runs a research and innovation practice and develops its own digital products.

<br>

---

## About this repository

This repository holds the source code for the official Wavetex website.

It contains two parts:

1. **The public website.** A responsive site that introduces Wavetex, its services, products and innovation work, and lets visitors get in touch.
2. **The inquiry service.** A backend that receives messages from the contact form, stores them, and sends the emails described below.

### How an inquiry is handled

When a visitor submits the contact form:

1. The service checks the message is valid and not spam.
2. It saves the request and gives it a reference number, for example `WTX-261201-A3F9C2`.
3. The visitor receives an email confirming that the request is **under review**.
4. The Wavetex team receives an email with the full request.
5. The team reviews the request and replies by email through the admin API. The Wavetex dashboard will use this API.

### How it is built

```mermaid
flowchart LR
    V([Visitor]) --> W[Website<br>React + Vite]
    W -- /api --> B[API<br>FastAPI]
    B --> D[(PostgreSQL)]
    B --> M[Company mail server]
    M -. confirmation email .-> V
    A([Wavetex dashboard]) -- admin API --> B
```

| Part | Technology |
|---|---|
| Website | React, Vite |
| API | FastAPI, SQLAlchemy, Pydantic |
| Database | PostgreSQL |
| Email | SMTP, using the company mailbox |
| Delivery | Docker and Nginx |

### Repository layout

```
wavetex/
├── frontend/             The website
│   ├── public/           Logo and static files
│   └── src/              Components and styles
├── backend/              The inquiry service
│   └── app/              Routes, models and email delivery
├── docs/assets/          Images used in this README
├── docker-compose.yml    Runs the website, API and database together
└── .env.example          Template for configuration
```

<br>

---

## Getting started

You will need **Node.js 20 or newer** and **Python 3.11 or newer**. Docker is optional.

### 1. Get the code and create your configuration

```bash
git clone https://github.com/<your-org>/<your-repo>.git
cd <your-repo>
cp .env.example .env
```

Open `.env` and fill in the values described under [Configuration](#configuration).

### 2. Start the project

**Option A: Docker** (runs everything together)

```bash
docker compose up --build -d
```

The website is then available at `http://localhost`.

**Option B: Development mode** (two terminals)

Start the API:

```bash
cd backend
python -m venv .venv
source .venv/bin/activate        # On Windows: .venv\Scripts\activate
pip install -r requirements.txt
uvicorn app.main:app --reload --port 8000
```

Start the website:

```bash
cd frontend
npm install
npm run dev
```

The website runs at `http://localhost:5173`. API documentation is at `http://localhost:8000/api/docs`.

<br>

---

## Configuration

All settings are stored in the `.env` file. Never commit this file to Git, because it contains passwords.

| Setting | What it is for |
|---|---|
| `DATABASE_URL` | Connection to the PostgreSQL database |
| `CORS_ORIGINS` | Website addresses allowed to call the API |
| `ADMIN_API_TOKEN` | Secret key that protects the admin API |
| `SMTP_HOST`, `SMTP_PORT`, `SMTP_SSL` | The company mail server |
| `SMTP_USER`, `SMTP_PASSWORD` | Login details for the company mailbox |
| `MAIL_FROM` | The sender name and address shown on outgoing email |
| `NOTIFY_TO` | The mailbox that receives new requests |
| `VITE_CONTACT_EMAIL` | Optional contact address displayed on the website |

<br>

---

## API reference

### Public endpoints

| Method | Endpoint | Description |
|---|---|---|
| `POST` | `/api/inquiries` | Submit a request and receive its reference number |
| `GET` | `/api/health` | Check that the service is running |

### Admin endpoints

These require the header `Authorization: Bearer <ADMIN_API_TOKEN>`.

| Method | Endpoint | Description |
|---|---|---|
| `GET` | `/api/admin/inquiries` | List requests. Filter with `?status=` |
| `GET` | `/api/admin/inquiries/{id}` | View one request and its replies |
| `PATCH` | `/api/admin/inquiries/{id}` | Change status to `under_review`, `in_progress`, `answered` or `closed` |
| `POST` | `/api/admin/inquiries/{id}/reply` | Send an email reply to the requester |

> **Note:** The admin token is a temporary measure. The Wavetex dashboard will add staff accounts, access roles, multi-factor authentication and audit logs.

<br>

---

## Brand

| Midnight Navy | Electric Blue | Turquoise | Wavetex Gold | Ice White |
|:---:|:---:|:---:|:---:|:---:|
| `#061329` | `#087EF5` | `#18C9C5` | `#F1B83F` | `#F3F7FC` |

Headlines use **Space Grotesk**. Body text uses **Inter**.

<br>

---

## Roadmap

**Completed**

- [x] Homepage design and content
- [x] Inquiry service with email confirmation

**Planned**

- [ ] Solutions, Projects, Insights and Careers pages
- [ ] Wavetex dashboard for reviewing and answering requests
- [ ] Privacy policy and terms
- [ ] Production deployment, backups and monitoring

Products, projects, leadership profiles and client work are published only after they are approved.

<br>

---

## Security

Please do not report security issues in a public issue. Contact the Wavetex team directly.

## License

Copyright © Wavetex. License terms to be confirmed.

<br>

---

<p align="center"><b>WAVETEX</b> &nbsp;·&nbsp; Technology in Motion.</p>
