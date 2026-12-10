# Cross-Lingual Title Verification

A Flask web application for comparing two titles written in the same or different languages. It estimates whether they express the same meaning and shows a similarity score, detected languages, and translation details when available.

The project is intended as a demonstration and research prototype. Its scores are estimates, not a guarantee of equivalence or a substitute for human review.

## Why use it

It can help identify likely duplicate or related titles across languages, for example in multilingual news collections, academic records, or product/catalog metadata. It compares title meaning rather than requiring exact word matches. It is not a full-document plagiarism detector.

## What it does

- Accepts two titles through a browser interface or JSON API.
- Detects the likely language of each title.
- Compares titles using multilingual LaBSE sentence embeddings.
- Optionally translates both titles to English with Facebook's NLLB-200 distilled 600M model, then compares the translations too.
- Returns the decision, scores, confidence, detected languages, and processing details.
- Uses CPU automatically, or CUDA when a compatible GPU-enabled PyTorch installation is available.

The verification combines direct and translated similarity when translation is available, then applies title-length and word-count heuristics. The current decision threshold is 0.75. Language detection and translation can be imperfect, especially for short titles, mixed-language text, and languages not explicitly mapped by the application.

## Requirements

- Python 3.10 or 3.11 (Python 3.11 is recommended)
- Internet access on first startup to download the pretrained models
- At least 8 GB RAM recommended; model loading and inference can be resource-intensive
- A CUDA-capable GPU is optional; CPU inference is supported but may be slower

The downloaded models are cached by Hugging Face in your user cache and are not stored in this repository.

## Installation

Clone the repository and enter its folder:

```bash
git clone https://github.com/ExoticApe-Exe/Cross-Lingual-Title-Verfication-Tribrid.git
cd Cross-Lingual-Title-Verfication-Tribrid
```

Create and activate a virtual environment.

**Windows PowerShell:**

```powershell
py -3.11 -m venv .venv
.\.venv\Scripts\Activate.ps1
```

**macOS / Linux:**

```bash
python3.11 -m venv .venv
source .venv/bin/activate
```

Install the dependencies:

```bash
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
```

For GPU acceleration, install the PyTorch build that matches your CUDA setup by following the [official PyTorch installation selector](https://pytorch.org/get-started/locally/). The application falls back to CPU when CUDA is unavailable.

## Run the application

Start the Flask server from the project directory:

```bash
python app.py
```

The first launch downloads and loads the LaBSE and NLLB-200 models and may take several minutes. Once ready, open [http://localhost:5000](http://localhost:5000). To use another port, set the `PORT` environment variable before starting the app:

**Windows PowerShell:**

```powershell
$env:PORT = "8000"
python app.py
```

**macOS / Linux:**

```bash
PORT=8000 python app.py
```

## API

The service also exposes JSON endpoints:

| Method | Endpoint | Purpose |
| --- | --- | --- |
| `GET` | `/health` | Report model availability and runtime information |
| `POST` | `/verify` | Compare two titles |
| `POST` | `/detect_language` | Detect the language of a text |
| `POST` | `/translate_title` | Translate a text (English is the default target) |

Example title comparison:

```bash
curl -X POST http://localhost:5000/verify \
  -H "Content-Type: application/json" \
  -d '{"title_a":"Deep learning for medical diagnosis","title_b":"Aprendizaje profundo para el diagnóstico médico","domain":"medicine","enable_translation":true}'
```

`title_a` and `title_b` are required and must be non-empty. `domain` is optional and defaults to `general`. `enable_translation` is optional and defaults to `true`; set it to `false` to use direct LaBSE comparison only.

The response includes `label` (`EQUIVALENT` or `NOT_EQUIVALENT`), `final_score`, `embedding_score`, optional `translation_score`, confidence, detected languages, and runtime details. The `/health` endpoint indicates whether the translation model loaded successfully; if it did not, verification can still use LaBSE alone.

## Project layout

```text
app.py             Flask application, model loading, verification logic, and API routes
requirements.txt   Python dependencies
templates/
  index.html       Web interface
static/
  script.js        Browser-side behavior and API requests
  style.css        Interface styles
.gitignore         Excludes local environments, generated files, and the large dataset
```

The local `data/large_dataset.csv` file is not included in the repository. It is not needed to run the web application and is over 500 MB.

## Important security and deployment note

This is a development-oriented application, not a hardened public service. The current Flask entry point enables debug mode and listens on all network interfaces. Run it only in a trusted environment; do not expose it directly to the public internet. Before deployment, disable debug mode and use a production WSGI server behind appropriate authentication and network controls.

## License and pretrained models

This project is licensed under the [MIT License](LICENSE). The pretrained LaBSE and NLLB-200 models have their own terms and usage conditions; review those terms on their respective model pages before redistribution or commercial use.
