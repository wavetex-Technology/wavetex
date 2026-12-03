<p align="center"> <img src="docs/assets/wavetex-banner.png" alt="Wavetex — Technology in Motion." width="100%"> </p> <p align="center"> <b>The official website and inquiry platform of Wavetex.</b><br> An African-founded technology and innovation company, building for a global market. </p> <p align="center"> <img alt="Status" src="https://img.shields.io/badge/status-in%20development-F1B83F?style=flat-square&labelColor=061329"> <img alt="React" src="https://img.shields.io/badge/React-18-087EF5?style=flat-square&labelColor=061329"> <img alt="FastAPI" src="https://img.shields.io/badge/FastAPI-Python%203.11+-18C9C5?style=flat-square&labelColor=061329"> <img alt="PostgreSQL" src="https://img.shields.io/badge/PostgreSQL-16-087EF5?style=flat-square&labelColor=061329"> <img alt="Docker" src="https://img.shields.io/badge/Docker-ready-18C9C5?style=flat-square&labelColor=061329"> </p> <p align="center"> <a href="#overview">Overview</a> · <a href="#architecture">Architecture</a> · <a href="#getting-started">Getting started</a> · <a href="#configuration">Configuration</a> · <a href="#api">API</a> · <a href="#roadmap">Roadmap</a> </p>
Overview

Wavetex engineers software, intelligent systems and digital infrastructure. This repository contains everything behind wavetex.com: the public website, and the service that receives, stores and answers business inquiries.

Capabilities presented on the site

Software Engineering · AI & Automation · Cloud & Infrastructure · UI/UX & Digital Design · IT & Cybersecurity · Digital Transformation

What the platform does

Presents the company, services, products and innovation work in a responsive, accessible site.
Receives inquiries through a validated, spam-protected contact form.
Confirms every request to the sender by email, stating that it is under review.
Notifies the Wavetex team and stores each request with a reference number.
Exposes an admin API so the Wavetex dashboard can review requests and reply by email.
Architecture
/api
confirmation
admin API
Visitor
Nginx
React + Vite site
FastAPI
PostgreSQL
Company mail server
Wavetex dashboard
Layer	Technology
Frontend	React, Vite
Backend	FastAPI, SQLAlchemy, Pydantic
Database	PostgreSQL
Email	SMTP (company mailbox)
Delivery	Docker, Nginx
Project structure
wavetex/
├── frontend/              Website (React + Vite)
│   ├── public/            Static assets and logo
│   └── src/               Components and styles
├── backend/               API service (FastAPI)
│   └── app/               Routes, models, schemas, mailer
├── docs/assets/           README and brand imagery
├── docker-compose.yml     Site + API + database
└── .env.example           Configuration template
Getting started

Requirements: Node.js 20+, Python 3.11+, Docker (optional)

bash
git clone https://github.com/<your-org>/<your-repo>.git
cd <your-repo>
cp .env.example .env            # then fill in your values

Run with Docker

bash
docker compose up --build -d    # site at http://localhost

Run for development

bash
# Terminal 1: API
cd backend
python -m venv .venv && source .venv/bin/activate   # Windows: .venv\Scripts\activate
pip install -r requirements.txt
uvicorn app.main:app --reload --port 8000

# Terminal 2: website
cd frontend
npm install
npm run dev                                         # http://localhost:5173

Interactive API docs: http://localhost:8000/api/docs

Configuration

All settings live in .env. Never commit this file.

Variable	Purpose
DATABASE_URL	PostgreSQL connection string (SQLite is used if unset)
CORS_ORIGINS	Comma-separated list of allowed site origins
ADMIN_API_TOKEN	Bearer token protecting /api/admin/*
SMTP_HOST SMTP_PORT SMTP_SSL	Company mail server
SMTP_USER SMTP_PASSWORD	Mailbox credentials
MAIL_FROM	Sender shown on outgoing email
NOTIFY_TO	Mailbox that receives new-request notifications
VITE_CONTACT_EMAIL	Public contact address shown on the site (optional)
API

Public

Method	Endpoint	Description
POST	/api/inquiries	Submit a request. Returns its reference number
GET	/api/health	Health check

Admin (requires Authorization: Bearer <ADMIN_API_TOKEN>)

Method	Endpoint	Description
GET	/api/admin/inquiries	List requests, filter with ?status=
GET	/api/admin/inquiries/{id}	One request with its replies
PATCH	/api/admin/inquiries/{id}	Set status: under_review, in_progress, answered, closed
POST	/api/admin/inquiries/{id}/reply	Email a reply to the requester

The static admin token is a temporary measure. The dashboard will introduce staff accounts, roles, multi-factor authentication and audit logs.

Brand
Midnight Navy	Electric Blue	Turquoise	Wavetex Gold	Ice White
#061329	#087EF5	#18C9C5	#F1B83F	#F3F7FC

Typography: Space Grotesk for headlines, Inter for text.

Roadmap
[x] Homepage design and content
[x] Inquiry service with email confirmation
[ ] Solutions, Projects, Insights and Careers pages
[ ] Wavetex dashboard for reviewing and answering requests
[ ] Privacy policy and terms
[ ] Production deployment, backups and monitoring

Products, projects, leadership profiles and client work are published only after approval.

Security

Do not open public issues for vulnerabilities. Contact the Wavetex team directly.

License

Copyright © Wavetex. License terms to be confirmed.

<p align="center"><b>WAVETEX</b> · Technology in Motion.</p>
