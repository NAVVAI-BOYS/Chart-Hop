# ChartHop · The Board Question Check

Single file demo. All logic runs in the browser. The server exists only to
host the page and answer the health check.

## Render settings

- Service type: Web Service
- Runtime: Python 3
- Root Directory: leave blank if this folder is the repo root, otherwise set it
  to the folder containing app.py
- Build Command: pip install -r requirements.txt
- Start Command: gunicorn app:app
- Health Check Path: /healthz

No environment variables are needed for this preview build.

## Run it locally

    pip install -r requirements.txt
    python app.py

Then open http://localhost:5000

## What is not built yet

This is a preview build and it says so on the page. The download, print,
WhatsApp and mailto buttons are all real. What is not wired up:

- the report emailing itself on unlock
- posting the lead to a human rather than staying in the browser
- the Book the working session button, which currently opens charthop.com

Wiring those needs a mail sender, a lead webhook or store, and the real
booking URL.
