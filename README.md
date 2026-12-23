# KrishiMitra

KrishiMitra helps an agriculture department spot crop stress from satellite data, send farmers advice by SMS, and check three weeks later whether the crop recovered. It is a student team project, not a deployed service.

## How it works

1. **District scan.** Ranks 25 districts in five states by risk, using MODIS vegetation data, rainfall, heat and weather alerts.
2. **Field check.** Draws a farmer's plot on a map and reads NDVI and moisture from Sentinel-2 at 10 m. Plots under 0.10 ha are flagged as too small to read reliably.
3. **Soil Health Card.** Gemini reads a photo of the card. Fixed rules then catch missing decimal points and unit mix-ups, and convert kg/ha into bags per acre.
4. **Advisory.** Drafts an SMS in Marathi, Hindi or Punjabi. The app compares every number with the English version before it can go out.
5. **Approval.** The officer who drafts a message can't approve it. A second officer has to.
6. **Follow-up.** Tracks the plot for 21 days. A person has to confirm recovery before a case closes.

Each step is written to an audit log where every entry is hashed with the one before it.

## Built with

- **Backend:** Python, FastAPI, SQLAlchemy, Pydantic
- **Frontend:** React, TypeScript, Vite, Tailwind CSS, Leaflet
- **Data:** Copernicus Sentinel-2, NASA MODIS, NASA POWER, Open-Meteo
- **Other services:** Google Gemini, TextBee for SMS

## Run it

You need Python 3.11+ and Node.js 18+.

Backend:

```bash
cd backend
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
cp .env.example .env
uvicorn app.main:app --port 8000 --reload
```

Add your own Copernicus and Gemini keys to `backend/.env` first. Leave the TextBee key blank to use the mock SMS gateway.

Frontend, in a second terminal:

```bash
cd frontend
npm install
npm run dev
```

The app opens at `http://localhost:5173` and the API docs are at `http://127.0.0.1:8000/docs`. To try the screens without the backend, set `VITE_USE_MOCKS=true` in `frontend/.env`.

Run the backend tests with `pytest` from the `backend` folder.

## Team

Hardik Khurana, Aryan Kumar, Arihant Kapkoti, Divisha Agarwal and Agamya Jain.

This is a copy of our working repo without its commit history.
