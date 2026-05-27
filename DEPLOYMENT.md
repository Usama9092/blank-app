This repository contains a Streamlit app served on port 8501. Deploy it as an always-on, public service on **Render.com** (free tier, no API token required).

## Deploy to Render (Recommended)

1. Go to [https://render.com](https://render.com) and sign in with GitHub.
2. Click **+ New** → **Web Service**.
3. Connect this repository (`Usama9092/blank-app`).
4. Render will auto-detect `render.yaml` and use the Dockerfile.
5. Click **Deploy**.

Your app will start on Render and get a public URL (e.g., `https://blank-app-streamlit.onrender.com`). It will auto-redeploy on every push to `main`.

## Local Docker Test

```bash
docker build -t streamlit-app .
docker run -p 8501:8501 streamlit-app
```

Visit `http://localhost:8501` in your browser.

## Alternative Deployments

- **Fly.io**: Requires `FLY_API_TOKEN` secret (uses `.github/workflows/deploy-fly.yml`).
- **Railway / Heroku**: Connect GitHub repo directly.
- **Local systemd**: Keep the app running on your machine with a system service.
