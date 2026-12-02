RIA – Real Estate Investment Agent (archived)

Status: archived prototype. RIA was my first attempt at an AI agent for Czech real estate investors. The ideas behind it were gradually rebuilt as custom automations for clients at AerisQ. This repository is kept as a skeleton of the original architecture and is no longer maintained.

What it was meant to do

Help an investor find flats worth buying without going through listings by hand:

Harvest listings from Czech real estate portals.
Clean and normalise the data (price, size, location, condition).
Match listings against the investor's criteria.
Report: estimate yield and generate an investment report for each candidate.
Architecture
src/
  harvester/   listing collection (httpx, BeautifulSoup, Playwright)
  cleaner/     normalisation and deduplication
  ai/          LLM-assisted extraction and scoring (OpenAI API)
  reporting/   investment report generation (Jinja2)
  database/    SQLAlchemy models, PostgreSQL
  auth/        user accounts (JWT, Argon2)
  api/         FastAPI app

CLI entry points: cli_search.py, cli_pipeline.py. Server: python run.py (FastAPI + Uvicorn).

What happened next

The standalone product was dropped in favour of tailored systems built inside real client projects at AerisQ, for example property screening with cadastre data and rent and renovation estimates, combined with location risks from satellite data (PhasQ).

Lessons learned
A generic tool for all investors was harder to sell than a system tailored to one client's process.
Scraping is the fragile part: portals change often, so data collection needs monitoring and fallbacks.
The valuable output is not the listing but the decision: a short, trustworthy report.
