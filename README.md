# SnapClass

SnapClass is an AI-powered attendance system concept for classrooms. The
product experience is designed around face-based attendance, sequential voice
identification, QR-based course enrollment, and attendance records for teachers
and students.

This repository contains the SnapClass landing page, built with Flask and
Jinja. The interactive attendance application is hosted separately:
**Live application:landing** https://snapclass-landing-umber.vercel.app/#

- **Live application:** https://snapclassatten.streamlit.app/

## Landing page features

- Responsive product landing page with feature and technology overviews.
- Teacher workflow walkthrough, from course management to attendance reports.
- Student workflow walkthrough for enrollment, biometric registration, and
  attendance tracking.
- Demo screenshots and calls to action linking to the interactive application.

The AI attendance capabilities described on the landing page belong to the
separately hosted application; this repository serves the landing page and its
static assets.

## Technology

- Python and Flask for the web server.
- Jinja templates for page rendering.
- HTML, CSS, and JavaScript for the landing page.
- Static images and fonts under `static/`.

## Run locally

Python 3 is required. From the project root, create and activate a virtual
environment, install the dependencies, and start the Flask development server.

### Windows PowerShell

```powershell
py -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
python app.py
```

### macOS or Linux

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
python app.py
```

Open **http://127.0.0.1:5002** in your browser. Stop the development server
with `Ctrl+C`.

## Project structure

```text
.
├── app.py                  # Flask application entry point
├── requirements.txt        # Python dependencies
├── templates/
│   └── index.html          # Landing page template
├── static/
│   ├── css/style.css       # Page styles
│   ├── js/script.js        # Client-side interactions
│   ├── fonts/              # Local fonts
│   └── img/                # Logos and product screenshots
└── vercel.json             # Vercel deployment configuration
```

## Deployment

The repository includes a `vercel.json` configuration for deploying the Flask
landing page to Vercel. The interactive attendance application remains
available at the live application link above.
