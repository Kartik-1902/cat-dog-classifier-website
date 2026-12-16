# Cat vs Dog Classifier (web frontend)

A React + Vite + Tailwind CSS frontend where you drag and drop a photo and see Cat/Dog predictions with confidence from three models (CNN, ANN, ResNet) served by a separate API.

> **Scope note:** this repository contains the **frontend only**. The prediction API and models live in another person's repository, [bismuth01/cat-dog-classifier-api](https://github.com/bismuth01/cat-dog-classifier-api). The backend is **not deployed**: per the original notes, free-tier hosting RAM was too limited, so you must run it yourself and point this frontend at it. Inference does **not** run in the browser: `frontend/src/App.jsx` sends the image to the API.

## What it does

1. Drop (or pick) one JPEG/JPG/PNG image.
2. The image is posted as multipart form data (field `file`) to `/api/predict_image`.
3. The response is read for `CNN`, `ANN` and `ResNet` entries, each with `prediction.class` and `prediction.confidence`; the UI shows one card per model with a confidence bar and a High / Moderate / Low label (thresholds 0.7 and 0.4 in `PredictionResult.jsx`).

## Architecture

```mermaid
flowchart LR
    U["User drops image"] --> D["Dropbox.jsx: react-dropzone"]
    D -->|"data URL"| A["App.jsx: axios POST /api/predict_image"]
    A -->|"dev server proxy, strips /api"| B[("bismuth01/cat-dog-classifier-api, set via VITE_API_BASE_URL")]
    B -->|"JSON with CNN, ANN, ResNet"| A
    A --> P["PredictionResult.jsx x3"]
```

In development, `frontend/vite.config.js` proxies `/api/*` to `VITE_API_BASE_URL` and strips the `/api` prefix.

## Features

| Feature | Where |
|---|---|
| Drag-and-drop or click-to-select upload (JPEG, JPG, PNG, one file) | `frontend/src/components/Dropbox.jsx` |
| Image preview and replace | `Dropbox.jsx` |
| Three model results with per-model loading and error states | `frontend/src/App.jsx`, `frontend/src/components/PredictionResult.jsx` |
| Confidence bar and confidence label | `PredictionResult.jsx` |
| Tailwind CSS 4 styling | `frontend/src/global.css`, utility classes in JSX |

## Tech stack

From `frontend/package.json`: React 19, Vite 6, Tailwind CSS 4, axios, react-dropzone, ESLint 9.

`package.json` also lists `@tensorflow/tfjs` and `@tensorflow-models/mobilenet`, and `frontend/public/models/` holds converted TF.js model files (`annjs_model`, `cnnjs_model`, `resnetjs_model`). **None of these are imported by the app code in `frontend/src`**; they are leftovers from an earlier in-browser approach (the commit "added api instead of tensorflow" switched to the API).

## Getting started

Prerequisites: Node.js and npm, and a running instance of [cat-dog-classifier-api](https://github.com/bismuth01/cat-dog-classifier-api) (see its README).

```bash
git clone https://github.com/Kartik-1902/cat-dog-classifier-website.git
cd cat-dog-classifier-website/frontend
npm install
```

Create `frontend/.env.local` (loaded by Vite, ignored by git):

```bash
VITE_API_BASE_URL=<your-backend-url>   # e.g. http://localhost:8000 if you run the API locally
```

```bash
npm run dev       # dev server (uses the /api proxy)
npm run build     # production build
npm run preview   # serve the production build
npm run lint      # ESLint
```

## Limitations

- Needs a running backend at `VITE_API_BASE_URL`; none is hosted.
- The `/api` proxy exists only in the Vite dev server. A static production build would need its own reverse proxy (or code changes) to reach the API.
- Error handling is a single "API request failed" message per model.
- No tests are included; model accuracy is not recorded in this repo.
- The repository is large (about 168 tracked files under `frontend/public/models/`, mostly TF.js weight shards) because of the unused TF.js models described above; the running app does not read them.
