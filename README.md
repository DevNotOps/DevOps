# Website Up/Down Checker

A small Flask app that checks whether a website is up and how fast it answers, packaged in Docker and built and pushed to Docker Hub by GitHub Actions.

## 1. The project and the problem it solves

It answers a simple question: "is this site up, and what is its latency?" You enter a URL and get the status and response time. Requests to localhost and private IP ranges are blocked, so the server cannot be used to probe an internal network.

## 2. Technologies and versions

- Python 3.9 (Docker base image `python:3.9-slim`)
- Flask, Requests
- Docker
- GitHub Actions

## 3. Requirements and dependencies

- Python 3.9+ or Docker
- Packages in `app/requirements.txt`: `flask`, `requests` (not version pinned)

## 4. Install and run

Locally:

```bash
pip install -r app/requirements.txt
python app/app.py
# open http://127.0.0.1:5000
```

With Docker:

```bash
docker build -t website-checker .
docker run -p 5000:5000 website-checker
```

## 5. Environment variables and secrets

The app needs none. The workflow needs two GitHub repository secrets: `DOCKERHUB_USERNAME` and `DOCKERHUB_TOKEN`.

## 6. How to use it

Open the page, type a URL (the `https://` prefix is added if missing) and submit. The app returns up/down status and latency, with a 10 second timeout. On every push or pull request to `master`, `.github/workflows/main.yml` builds the image and pushes `testing_service:latest` to Docker Hub.

## 7. Screenshots / demo

No screenshots or hosted demo yet.

## 8. Tests

There are no automated tests yet.
