<p align="center"><img src="assets/banner.svg" width="100%" alt="Autoblogger: AI blog automation from RSS and news to WordPress and Webflow" /></p>

# Autoblogger: AI Blog Automation for WordPress and Webflow

Autoblogger turns RSS feeds and news sources into SEO-ready blog posts, then publishes them to WordPress, Webflow or any webhook on a schedule you set.

<p align="center"><img src="https://github.com/user-attachments/assets/154c6742-a1ba-4083-a5c0-4fea696050ed" width="100%" alt="Autoblogger dashboard" /></p>

## Features

- **RSS and news sources:** collects new articles automatically
- **AI writing:** drafts new posts with OpenAI or Google Gemini
- **SEO checks:** scores title length, meta description, headings and keywords
- **Publishing:** WordPress, Webflow and custom webhooks
- **Scheduling:** set how often each project publishes
- **Dashboard:** manage projects, sources, posts and schedules in one place

Review drafts before they go live, and make sure you have the right to reuse your sources.

## Tech stack

FastAPI, SQLModel, PostgreSQL, Celery, Redis, Next.js, Tailwind CSS and Docker.

## Quick start

You need Docker, Docker Compose and an OpenAI or Gemini API key.

```bash
git clone https://github.com/sentu1993/autoblogger.git
cd autoblogger
```

Create a `.env` file in the project folder:

```env
DATABASE_URL=postgresql://postgres:postgres@db:5432/autoblogger
REDIS_URL=redis://redis:6379/0
OPENAI_API_KEY=
GEMINI_API_KEY=
ENCRYPTION_KEY=use-a-random-32-character-string
SECRET_KEY=use-a-long-random-string
```

Then start it:

```bash
docker-compose up --build
```

The dashboard runs at `http://localhost:3000` and the API at `http://localhost:8000`. For hosting, see the [deployment guide](DEPLOYMENT.md).

## Screenshots

<img src="https://github.com/user-attachments/assets/fe9ccec5-92d3-4cfb-8276-517175ecdc65" width="49%" alt="Autoblogger screenshot 2" />
<img src="https://github.com/user-attachments/assets/176aae58-a28b-4900-9d4d-de3d1de5e7dc" width="49%" alt="Autoblogger screenshot 3" />
<img src="https://github.com/user-attachments/assets/f0687729-27dc-446d-a2c7-79573cdb5693" width="49%" alt="Autoblogger screenshot 4" />
<img src="https://github.com/user-attachments/assets/7c5a2afd-15aa-4604-b73a-9b473d52075f" width="49%" alt="Autoblogger screenshot 5" />

## Project structure

```text
backend/    FastAPI app, database models and Celery tasks
frontend/   Next.js dashboard
```

## Contributing

Issues and pull requests are welcome.

## About the author

Built by [Souptik Guha Roy](https://github.com/sentu1993), AI engineer and technical virtual assistant. See more work at [souptik.site](https://souptik.site).
