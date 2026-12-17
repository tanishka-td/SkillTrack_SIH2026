# SkillTrack

SkillTrack is a longitudinal outcome-tracking platform for government skilling programmes. It follows a trainee from enrolment through training to employment and answers the question the scheme is actually paying for: did the training lead to a job, at what wage, and did the job last?

Built for Smart India Hackathon 2026.

**Live demo:** [tanishka-td.github.io/SkillTrack_SIH2026](https://tanishka-td.github.io/SkillTrack_SIH2026/)

## What it does

- **Trainee view:** profile, training history, certification status, follow-ups, and job matches.
- **Government official view:** a programme dashboard with placement rate, wage growth, retention at 3, 6 and 12 months, course and provider performance, follow-up compliance, and placement verification.
- **Analytics API:** the same metrics over HTTP so the numbers can be used outside the UI.
- **Analytics dashboard:** a separate Streamlit app for exploring the same metrics interactively.

## Architecture

```
frontend/                       static HTML, CSS and JavaScript, no build step
  |
  |-- Supabase JS client -----> Supabase (auth, trainee and official records)
  |
  +-- fetch() ----------------> FastAPI (api/api.py) ---> SQLite, built at image build
                                     |
                                     +--> analytics/metrics.py      placement, retention, wage growth, relevance, composite score
                                     +--> analytics/nlp_analysis.py keyword-rule reason classification and insights
                                     +--> analytics/ml_models.py    scikit-learn and XGBoost demo models
                                     +--> analytics/llm_client.py   optional Gemini call for insights
```

The frontend is plain HTML and JavaScript served as static files. Two data paths run from it:

1. Trainee and official pages read and write through the Supabase JavaScript client (`frontend/supabase.js`).
2. The government dashboard reads its programme data from `GET /api/demo/programme-data` on the FastAPI service. In `frontend/govt_dashboard.js` this is the `DEMO_MODE` path, and the response is shaped to match what the dashboard expects.

The API also exposes the metric endpoints (`/api/metrics/placement-rate`, `/api/metrics/retention`, `/api/metrics/wage-growth`, `/api/metrics/relevance`, `/api/metrics/composite-score`, `/api/metrics/skill-gap`, `/api/metrics/impact-index`), reason and insight endpoints, ML demo endpoints, follow-up compliance and risk, and placement validation. If `ANALYTICS_API_KEY` is set in the environment, every endpoint except `/health` requires it in an `X-API-Key` header. If it is unset, the check is skipped.

## Run it

### API and demo data with Docker

The image installs the dependencies, generates the demo database at build time, and starts uvicorn on port 8000.

```sh
docker build -t skilltrack .
docker run -p 8000:8000 skilltrack
```

### API locally

```sh
python -m pip install -r requirements.txt
cd database && python build_data.py && cp -r data/* ../data/ && cd ..
uvicorn api.api:app --reload --port 8000
```

`database/build_data.py` runs `database/generate_data.py`, which builds a synthetic dataset at `data/skilling_outcomes_demo.db`. `database/etl_from_supabase.py` is the path to a real Supabase project instead, and it is not wired into the build: it needs `SUPABASE_URL` and the service role key in your environment.

### Frontend

Serve `frontend/` over HTTP. Opening the HTML files from disk breaks the module and Supabase calls.

```sh
python -m http.server 5500 --directory frontend
```

### Analytics dashboard

A separate Streamlit app renders the same metrics from the same SQLite database.

```sh
streamlit run api/app.py
```

## Data

`data/demo/` holds the demo CSVs: trainees, courses, providers, districts, cohorts, training, employment, verification, follow-ups and the mapping tables between them. Every number in the demo is synthetic.

## Deployment

`.github/workflows/deploy-pages.yml` publishes `frontend/` to GitHub Pages on every push to `main`. The API is deployed separately, and the `Dockerfile` builds it for any container host.

The browser calls the API cross-origin, so the API's CORS allow-list in `api/api.py` has to include the origin serving the frontend. It currently allows the Vercel deployment and GitHub Pages.

## Known limits

- The demo data is synthetic, so the ML accuracy numbers are illustrative.
- Reason classification is keyword rules. `analytics/llm_client.py` can call Gemini instead, but the API does not use it by default.
- API auth is a single shared key, not per-user auth. Trainee and official accounts live in Supabase.
- CORS lists fixed origins, so a new host has to be added in `api/api.py`.

## Who built what

- **Tanishka Dass** ([@tanishka-td](https://github.com/tanishka-td)): the FastAPI service, the analytics and ML modules, the database build and synthetic data generator, the Docker image, most of the frontend pages, and the deployment setup.
- **[@sharmashres](https://github.com/sharmashres)**: the landing page, and the trainee training and help pages and their styling.
- **Sanskriti Kotnala** ([@kotnalasanskriti](https://github.com/kotnalasanskriti)): the government login and government dashboard pages and their styling.
