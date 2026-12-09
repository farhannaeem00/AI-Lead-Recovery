# LeadFlow Frontend

React and Vite frontend for the AI Lead Recovery & CRM Automation application.

## Requirements

- Node.js 20.19+ or 22.12+
- npm

## Local development

From this directory:

```bash
npm install
npm run dev
```

The Vite development server runs at http://localhost:5173 and proxies `/api` requests to the FastAPI backend at http://127.0.0.1:8000.

## Configuration

Set `VITE_API_BASE_URL` when the frontend should call a backend API directly. If it is not set, the frontend uses the configured default API endpoint in `src/api.js`. Do not put private API keys or server-side secrets in Vite environment variables; values prefixed with `VITE_` are exposed to the browser.

## Quality checks

```bash
npm run lint
npm run build
```

See the repository root README for backend setup, database migrations, authentication configuration, and deployment guidance.
