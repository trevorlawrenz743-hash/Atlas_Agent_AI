![atlas](https://github.com/trevorlawrenz743-hash/Atlas_Agent_AI/blob/main/assets/Atlas-1.jpg?raw=true)
# Atlas Receptionist
# ATLAS | AI-Powered Receptionist & Intelligent Customer Intake System
**Applied AI · Backend Engineering · Cloud Deployment · Business Process Automation**

## Project Overview

ATLAS is a cloud-deployed, AI-powered receptionist designed to automate customer intake and service request management for local home service businesses.

Developed using Python, Flask, Twilio's Voice API, and the OpenAI API, ATLAS combines conversational artificial intelligence with rule-based decision-making to process inbound calls, capture structured customer information, classify service inquiries, and prioritize urgent requests.

The application utilizes a webhook-driven architecture deployed on Render, enabling inbound telephone calls to be processed through a cloud-hosted backend without requiring a locally running server.

ATLAS incorporates a SQLAlchemy database layer designed to support multi-business routing, industry-specific configurations, returning-customer recognition, service request management, and appointment requests.

The project demonstrates the practical application of artificial intelligence, relational database design, backend software engineering, third-party API integration, and cloud deployment to address real-world business challenges.

## Business Problem

Local service businesses frequently encounter operational challenges related to missed calls, repetitive customer intake, inconsistent documentation, and the identification of urgent service requests.

ATLAS was developed to address these challenges through:

- Automated inbound call handling.
- Standardized customer information collection.
- Intelligent service inquiry classification.
- Emergency detection and request prioritization.
- Structured customer and service request management.
- Automated business email notifications.

## Core Capabilities

### Intelligent Customer Intake

- Processes inbound telephone calls through Twilio's Voice API.
- Captures caller names, phone numbers, service addresses, issue descriptions, urgency levels, and preferred follow-up times.
- Provides voice-based customer interaction through text-to-speech technology.
- Combines AI-driven classification with predefined business rules.

### Multi-Business Architecture

- Supports business-specific configurations through a SQLAlchemy database layer.
- Routes inbound calls based on the receiving Twilio phone number.
- Supports industry-specific profiles for HVAC, plumbing, roofing, electrical, and general service businesses.
- Provides a foundation for returning-customer recognition and service request history.

### Data Management & Notifications

- Supports relational storage of customer and service request information.
- Generates completed-call transcript files.
- Delivers completed-call summaries through configurable SMTP email notifications.
- Supports SQLite for local development and PostgreSQL configuration for cloud environments.

### Cloud Deployment

- Successfully deployed on Render.
- Integrates Twilio Voice API through HTTPS webhooks.
- Utilizes Gunicorn as the application server for the documented Render deployment configuration.
- Manages sensitive credentials through environment variables.
![Atlas](https://raw.githubusercontent.com/trevorlawrenz743-hash/Atlas_Agent_AI/ff6ce7fd17505330e3218dc051333d98d70a49de/assets/download.svg)
## Technology Stack

| Technology | Application |
|---|---|
| Python | Core application and business logic |
| Flask | Backend framework and webhook endpoints |
| OpenAI API | Conversational AI and inquiry classification |
| Twilio Voice API | Inbound telephony integration |
| SQLAlchemy | Object-relational mapping and database access |
| SQLite | Local database development |
| PostgreSQL | Supported cloud database configuration |
| Render | Cloud application hosting |
| Gunicorn | Application server |
| SMTP | Automated business email notifications |
| Git & GitHub | Version control and source code management |

## Project Status

**Cloud-deployed prototype — active development**

ATLAS has progressed beyond local development to cloud deployment with integrated telephony and AI capabilities.

Current development priorities include expanding database-backed customer management, improving multi-business functionality, implementing database migrations, and integrating external calendar providers for confirmed appointment scheduling.

Appointment requests are currently captured as customer preferences rather than confirmed bookings.
Atlas is a Flask/Twilio AI receptionist prototype for local service businesses.

Current capabilities:

- Answers inbound Twilio calls.
- Uses a female TTS voice by default.
- Captures caller name, phone, service address, issue, urgency, and preferred follow-up time.
- Sends a completed-call email notification to the business when SMTP settings are configured.
- Saves completed calls to local transcript files.
- Can connect to a SQLAlchemy database layer for multi-business routing, returning-customer recognition, service requests, and future appointment requests.

## Project Structure

```text
twilio_app.py
ai_receptionist.py
atlas_db_layer/
  appointment_service.py
  business_config.py
  database.py
  models.py
  repositories.py
  schema.sql
seed_first_business.py
requirements.txt
render.yaml
.env.example
.gitignore
```

## Local Setup

Create a virtual environment if you want one:

```bash
python3 -m venv .venv
source .venv/bin/activate
```

Install dependencies:

```bash
python3 -m pip install -r requirements.txt
```

Create your local `.env` from the example:

```bash
cp .env.example .env
```

Then edit `.env` and add your real Twilio credentials.

Start Flask locally:

```bash
python3 twilio_app.py
```

Check the running version:

```bash
curl http://127.0.0.1:5002/version
```

## Seed The First Business

For local SQLite testing:

```bash
python3 seed_first_business.py --name "ABC Heating & Air" --twilio-number "+15125551212" --industry hvac
```

Use your real Twilio number. The app maps inbound calls by Twilio's `To` number.

Supported industry profiles:

```text
hvac
plumbing
roofing
electrical
general
```

Each Twilio number can map to a different business and industry:

```bash
python3 seed_first_business.py --name "Demo Plumbing" --twilio-number "+15125550001" --industry plumbing
python3 seed_first_business.py --name "Demo Roofing" --twilio-number "+15125550002" --industry roofing
python3 seed_first_business.py --name "Demo Electrical" --twilio-number "+15125550003" --industry electrical
```

To attach a business-specific notification email:

```bash
python3 seed_first_business.py --name "ABC Heating & Air" --twilio-number "+15125551212" --industry hvac --notification-email "owner@example.com"
```

## Email Notifications

SMS follow-up is disabled by default:

```text
SMS_FOLLOWUP_ENABLED=0
```

To email completed call summaries to the business, configure SMTP:

```text
BUSINESS_NOTIFICATION_EMAIL=owner@example.com
SMTP_HOST=smtp.example.com
SMTP_PORT=587
SMTP_USERNAME=notifications@example.com
SMTP_PASSWORD=your_smtp_password
SMTP_FROM_EMAIL=notifications@example.com
```

If a business has its own `notification_email`, Atlas uses that first. Otherwise it falls back to `BUSINESS_NOTIFICATION_EMAIL`.

## Twilio Webhook

After deploying, set your Twilio Voice webhook to:

```text
https://your-render-app.onrender.com/voice
```

Use `POST`.

## Render

Create a Render web service from this GitHub repo.

Recommended start command:

```bash
gunicorn twilio_app:app
```

Recommended build command:

```bash
pip install -r requirements.txt
```

Set environment variables in Render instead of committing secrets.

## Database

Locally, the default database is:

```text
sqlite:///atlas_local.db
```

On Render, create a Render Postgres database and set:

```text
DATABASE_URL=<Render internal Postgres URL>
```

For the pilot phase, `DB_AUTO_INIT=1` lets the app create tables automatically at startup. Later, replace this with migrations.

## Appointment Status

Atlas currently captures preferred appointment times as appointment requests.

It should say:

```text
I will include that preferred time so the team can confirm availability.
```

It should not say:

```text
You are booked for tomorrow at 2 PM.
```

Confirmed booking should wait until Google Calendar or another calendar provider is connected.
