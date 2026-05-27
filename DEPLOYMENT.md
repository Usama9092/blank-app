This repository contains a Streamlit app served on port 8501. To run it as an always-on, public service you can deploy the included Docker image to a cloud host.

Recommended options (no code changes needed):

- Fly.io (recommended for small apps): fast, "always-on" apps. Install `flyctl`, then from this repo:

```bash
flyctl launch --name my-streamlit-app --port 8501
# follow prompts (use the Dockerfile)
flyctl deploy
```

- Render / Railway: connect your GitHub repo to Render or Railway and use the provided `Procfile` or `Dockerfile`. Note: free Render services may sleep after inactivity; paid plans keep apps always-on.

Quick local Docker test:

```bash
docker build -t streamlit-app .
docker run -p 8501:8501 streamlit-app
```

If you want, I can:
- create a `fly.toml` and run `flyctl` (requires your Fly account token), or
- create a GitHub Action to auto-deploy to a provider (requires provider/secret access).
