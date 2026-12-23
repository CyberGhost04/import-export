# Akshatra Bluewater Logistics (ABL)

An import/export company website with an independent React/Vite front end and FastAPI backend. The backend currently serves editable trade data from JSON. The front end loads its portfolio and destination content exclusively from the API, keeping data access ready to move to a database later.

## Project structure

```text
.
├── backend/
│   ├── app/
│   │   ├── api/          # HTTP routes
│   │   ├── data/         # File-backed sample data
│   │   ├── schemas/      # Validated API response models
│   │   ├── services/     # Data access and business logic
│   │   └── main.py       # FastAPI app and middleware
│   └── requirements.txt
└── frontend/
    ├── src/
    │   ├── components/   # Page sections, trade detail pages and shared icons
    │   ├── services/     # API client
    │   ├── App.jsx
    │   └── styles.css
    └── package.json
```

## Run locally

### Backend

From `backend`:

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install -r requirements.txt
uvicorn app.main:app --reload
```

The API is available at `http://localhost:8000/api/trade-data`; interactive docs are at `http://localhost:8000/docs`.

### Front end

From `frontend`:

```powershell
npm install
npm run dev
```

The site runs at `http://localhost:5173`. To point the app at another API host, set `VITE_API_URL` to the API base path (for example, `https://api.example.com/api`).

## Deploy to Vercel

Deploy the frontend and API as two Vercel projects connected to this same GitHub repository. This lets Vercel use its Vite and FastAPI runtimes independently.

### 1. Deploy the API

1. In Vercel, choose **Add New** > **Project** and import this repository.
2. Set **Root Directory** to `backend` and leave the detected FastAPI framework settings as-is.
3. Deploy. The API endpoint will be `https://<api-project>.vercel.app/api/trade-data`; `/health` is also available for a quick check.

### 2. Deploy the frontend

1. Import the same repository again as a new Vercel project.
2. Set **Root Directory** to `frontend`. Vercel should detect Vite, use `npm run build`, and use `dist` as the output directory.
3. In **Environment Variables**, add `VITE_API_URL` with the API base URL, including `/api` (for example, `https://<api-project>.vercel.app/api`). Add it for Production, Preview, and Development as needed.
4. Deploy or redeploy after setting the variable. The frontend's `/trade/<category-id>` routes are handled by `frontend/vercel.json`.

The API allows Vercel `*.vercel.app` origins and local Vite origins. If you use a custom frontend domain, set `CORS_ALLOWED_ORIGINS` on the API project to that exact origin (for example, `https://www.example.com`, with no trailing slash). For multiple custom domains, provide a comma-separated list.

## Deploy to Render

The repository includes a Render Blueprint (`render.yaml`) that builds the Vite frontend and packages it with the FastAPI backend in one Docker web service. FastAPI serves both the API under `/api` and the built frontend, including client-side routes such as `/trade/<category-id>`.

1. Push this repository to GitHub.
2. In the [Render Dashboard](https://dashboard.render.com/), choose **New** > **Blueprint**.
3. Connect the GitHub repository and select the branch to deploy. Render will find `render.yaml`; review the service and click **Apply**.
4. Once deployment finishes, open the service URL. The API health check is at `/health`.

The Docker build sets the frontend API base URL to `/api`, so browser requests stay on the same Render service. On Render's free web-service plan, the service may spin down after inactivity; the first request after that can take longer while it starts again.

## Updating trade content

Edit `backend/app/data/trade_data.json`. The `content` object holds the site title, navigation, all section headings and copy, accessibility labels, and detail-page labels. The `categories`, `markets` and `trade_insights` objects hold showcase data. Each trade category includes its overview, indicative routes, transport modes, handling notes and gallery entries. Set a gallery entry's `image` to a public image path when a photo is ready; leave it `null` to show the designed placeholder. The API validates the data against the response models in `backend/app/schemas/trade.py`; keep those in sync when changing the data shape.

Clicking a trade category opens a shareable detail page at `/trade/<category-id>`. Routes and logistics are illustrative and should be confirmed for each actual enquiry. When the API is unavailable, the website displays a loading/error state rather than substituting hard-coded content.

Trade portfolio and destination details are indicative and should be confirmed for each enquiry.
