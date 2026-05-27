# HRDM App — Streamlit Cloud and Codespaces Ready

## Important
Do NOT run this app using:

```bash
python app.py
```

Run it using:

```bash
streamlit run app.py
```

or:

```bash
python -m streamlit run app.py --server.port=8501 --server.address=0.0.0.0 --server.headless=true
```

## Local / Codespaces Run

```bash
pip install -r requirements.txt
streamlit run app.py --server.port=8501 --server.address=0.0.0.0 --server.headless=true
```

Then open forwarded port:

```text
8501
```

In GitHub Codespaces:
1. Open the Ports tab.
2. Find port 8501.
3. Set visibility to Public if you want to share temporarily.
4. Open the browser link.

Codespaces is NOT 24/7 hosting. If Codespaces stops, the app stops.

## Streamlit Cloud 24/7 Public Deployment

Upload these files to GitHub:

```text
app.py
requirements.txt
.streamlit/config.toml
```

Then go to:

```text
https://share.streamlit.io
```

Create New app:
- Repository: your GitHub repo
- Branch: main
- Main file path: app.py

Your app will be live at:

```text
https://your-app-name.streamlit.app
```

## Subdomain training.psbureau.org

Streamlit Cloud does not directly provide full custom domain mapping on all plans.
Use one of these options:

### Option A: Redirect
In cPanel, create a redirect from:

```text
training.psbureau.org
```

to your Streamlit URL.

### Option B: Embed page
Upload `training_subdomain_index_template.html` to your subdomain and replace:

```text
https://YOUR-APP.streamlit.app/?embed=true
```

with your actual Streamlit app URL.

## Default Login
Admin:
- Login ID: admin
- Password: Admin@1234
