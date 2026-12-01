# KneeNova

<img src="project-motion.gif" width="920" alt="A scan marker travels across a stylized knee joint." />

KneeNova is a research workspace for exploring knee MRI studies. A user uploads a DICOM archive, picks an image series, inspects its slices and reviews model scores alongside a report. The web viewer and the inference service handle different parts of that process.

## From study to report

<img src="workflow.gif" width="920" alt="KneeNova workflow: Upload, then Select series, then Score, then Review." />

1. **Inspect the archive.** The React client sends the file to `/inspect` and lets the user choose a series.
2. **Select the images.** The client sends the archive and selected series identifier to `/analyze`. The Python service samples slices and resizes the images to 224 × 224.
3. **Score the series.** A PyTorch model uses EfficientNet-B0 to extract features across slices. Its 12 outputs cover ligament and meniscus findings, osteoarthritis, fluid-related findings and bone injury.
4. **Review the results.** The viewer and report let a reader examine the images alongside those model outputs. The scores are research outputs and require independent clinical interpretation.

## Run locally

The [backend](backend/app.py) expects the trained checkpoint at `backend/models/kneenova_final_best.pth`. Supply the matching checkpoint before starting the service.

```sh
cd backend
python -m pip install -r requirements.txt
python -m uvicorn app:app --host 127.0.0.1 --port 8000
```

In a second terminal, run these commands from the repository root.

```sh
npm install
npm run dev
```

Open the address printed by Vite. The [frontend API client](src/services/api.js) connects to the backend on port 8000. Use a de-identified study for a demonstration.

[Related project documentation](https://github.com/Zameer17/KneeNova)
