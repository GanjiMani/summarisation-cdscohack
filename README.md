# Regulatory Summarizer

## Backend (FastAPI)

1. Install dependencies from `backend/requirements.txt`.
2. Ensure `.env` in the repo root contains `OPENAI_API_KEY`.
3. Run the API with `uvicorn app.main:app --reload --host 0.0.0.0 --port 8000`.
4. The exposed routes are:
   - `POST /route-applicationsummariser` (accepts PDFs)
   - `POST /route-saereports` (accepts PDFs)
   - `POST /route-meeting-transcripts` (accepts `.txt` files)

Each route expects multipart/form-data under the `files` field and returns the respective JSON template filled by OpenAI.

## Frontend (React + Vite)

1. From `frontend`, run `npm install` (or `yarn`).
2. Launch the dev server with `npm run dev`.
3. Select a workflow, upload the required documents, and submit. The form posts to the FastAPI routes using `fetch`.

Ensure the frontend runs on `http://localhost:5173` so it matches the backend's CORS allow list.
