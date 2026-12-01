<div align="center"> <img src="frontend/public/logo.jpg" alt="Wavetex — Technology in Motion." width="560"> <br>

African-founded. Globally focused.

Wavetex is a technology and innovation company specializing in software engineering, artificial intelligence, digital transformation, automation, and technology infrastructure.

<br>

Show Image Show Image Show Image Show Image

</div>
About Wavetex

Wavetex builds intelligent digital solutions that address real-world challenges. Through software engineering, artificial intelligence, automation, digital infrastructure, and emerging technologies, we help businesses, institutions, and individuals unlock new possibilities.

Founded in Africa with a global vision, Wavetex brings together creativity, engineering excellence, and innovation to develop technology that creates lasting impact.

	
Vision	To become a globally recognized technology and innovation company originating from Africa, shaping the future through intelligent technology and transformative digital solutions.
Mission	To engineer innovative, reliable, and accessible technology solutions that empower businesses, connect communities, and accelerate digital progress.
Purpose	To make technology a powerful instrument for solving problems, creating opportunities, and transforming the future.
Core values

Innovation · Excellence · Integrity · Collaboration · Impact · Adaptability

What we do
Area	Scope
Software Engineering	Custom software, web and mobile applications, APIs, SaaS platforms, and enterprise systems
AI & Automation	AI-powered systems, intelligent assistants, machine learning, and workflow automation
Cloud & Infrastructure	Cloud deployment, hosting, DevOps, networking, and infrastructure management
UI/UX & Digital Design	UI/UX design, product design, branding, and digital transformation experiences
IT & Cybersecurity	Cybersecurity and IT support for the systems we build and manage
Digital Transformation	Moving organizations onto intelligent digital foundations

Wavetex also runs Research & Innovation (prototypes and emerging technology) and Digital Products (development and commercialization of proprietary products).

This repository

The source code for the official Wavetex website, including the public site and the service that receives, stores and answers contact requests.

wavetex/
├── frontend/          React + Vite website
│   ├── public/        Logo and static assets
│   └── src/           Components, sections and styles
├── backend/           FastAPI service
│   └── app/           API routes, models, email delivery
├── docker-compose.yml Production-style stack (site, API, database)
└── .env.example       Configuration template
How contact requests work
A visitor submits the contact form.
The request is validated, spam-checked, rate limited, and saved with a reference number.
The visitor receives an email confirming the request is under review.
The Wavetex team is notified by email.
The team reviews and replies through the admin API, which will power the Wavetex internal dashboard.
Getting started

Requirements: Node.js 20+, Python 3.11+, and optionally Docker.

Configure

bash
cp .env.example .env
# fill in the SMTP details, notification address and ADMIN_API_TOKEN

Backend

bash
cd backend
python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
pip install -r requirements.txt
uvicorn app.main:app --reload --port 8000

API documentation is served at http://localhost:8000/api/docs.

Frontend (in a second terminal)

bash
cd frontend
npm install
npm run dev                      # http://localhost:5173

Docker

bash
docker compose up --build -d     # http://localhost
Admin API

Requests to /api/admin/* require Authorization: Bearer <ADMIN_API_TOKEN>.

Method	Endpoint	Purpose
GET	/api/admin/inquiries	List requests, optionally by ?status=
GET	/api/admin/inquiries/{id}	View one request and its replies
PATCH	/api/admin/inquiries/{id}	Update status (under_review, in_progress, answered, closed)
POST	/api/admin/inquiries/{id}/reply	Email a reply to the requester

The static token is a temporary measure. The dashboard will add staff accounts, role-based access, multi-factor authentication and audit logs.

Brand
Color	Hex	Use
Midnight Navy	#061329	Primary brand color
Electric Blue	#087EF5	Buttons, links, interaction
Turquoise	#18C9C5	Secondary highlights
Wavetex Gold	#F1B83F	Restrained accents
Ice White	#F3F7FC	Light sections

Typefaces: Space Grotesk for headlines, Inter for body text.

Status and roadmap

The website is in active development.

[x] Homepage design and content
[x] Contact request service with email confirmation
[ ] Solutions, Projects, Insights and Careers pages
[ ] Wavetex internal dashboard (review and reply to requests)
[ ] Privacy policy and terms
[ ] Production deployment, backups and monitoring

Products, projects, leadership profiles and client work are published only once approved.

Security

Never commit .env or any credentials. To report a vulnerability, contact the Wavetex team directly rather than opening a public issue.

License

Copyright © Wavetex. License terms to be confirmed by the company.

<div align="center">

WAVETEX · Technology in Motion.

</div>
