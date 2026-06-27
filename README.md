# Thermovision-AI

Thermovision-AI is a research and prototype project for automated wildfire/thermal anomaly detection using thermal imagery. The system combines object detection (YOLO), image-to-image translation (CycleGAN), and Explainable AI (Grad-CAM) visualizations to produce detections, confidence scores, and human-interpretable explanations.

## Key Features

- Thermal object detection (YOLO) for identifying possible fire/smoke regions.
- Explainable AI (Grad-CAM) overlays to highlight regions that influenced the detector.
- CycleGAN-based image translation for dataset augmentation and domain adaptation.
- Utilities for preparing YOLO datasets and running analysis pipelines.
- Simple UI (`app.py`) to view detection + explanation outputs and summaries.

## Quick Start

1. Create a Python environment (recommended: Python 3.8+).

   ```bash
   python -m venv .venv
   .\.venv\Scripts\activate
   pip install -r requirements_xai.txt
   ```

2. Run the UI (example):

   ```bash
   python app.py
   ```

3. See outputs in the `outputs/`, `results/`, and `xai_outputs/` folders.

## Important Files & Scripts

- `app.py` — simple UI to view detection and XAI outputs
- `train_thermal_model.py` — training script for detection model
- `thermal_fire_pipeline.py` — end-to-end detection + analysis pipeline
- `prepare_yolo_dataset.py` — helper to build YOLO dataset structure
- `explainable_ai_gradcam.py` — generate Grad-CAM explanations
- `results/` — summary markdown and figures
- `xai_outputs/` — generated explanation images and text

## Team

The project is developed by a small team. Update these names with your actual team members:

- Nidhi (you)
- Member 1 — Replace with name
- Member 2 — Replace with name
- Member 3 — Replace with name

If you provide the exact names and roles, I will update this section.

## License

This repository does not include a license file by default. Add a `LICENSE` if you want to make the code open-source.

## Contact

For questions, open an issue or contact the repository owner.
