# project_ml – Expected Goals (xG) model

ESILV A4 Machine Learning project. We predict the probability that a football shot becomes a goal (its **xG**) using only what is known before the shot: position, body part, type of play, pressure, positions of the other players.

**Team:** Roy WEHBE, Thomas ANQUETIN, Floren SEYDOUX, Casimir REY

**Data:** [StatsBomb Open Data](https://github.com/statsbomb/open-data), loaded with the `statsbombpy` package.

## Setup

**1. Clone the repository**
```bash
git clone <repo-url>
cd project_ml
```

**2. Create and activate a virtual environment**
```bash
python -m venv venv
```
- Windows (PowerShell): `venv\Scripts\Activate.ps1`
- macOS / Linux: `source venv/bin/activate`

**3. Install the dependencies**
```bash
pip install -r requirements.txt
```

**4. Open the notebook**

Open `main.ipynb` in VS Code (or Jupyter) and select the `venv` Python as the kernel.

**5. Run the notebook**

The first run downloads every match from StatsBomb, which takes a long time. The shots are saved in `data/`, so later runs skip the download. If the download stops in the middle, re-run the cell and it continues where it stopped.

## Repository content
| File | Description |
|------|-------------|
| `main.ipynb` | All the project code: data loading, cleaning, baseline (sections 1-6), Week 3 models and analysis (sections 7-12) |
| `requirements.txt` | Python packages |
| `Week1.pdf` | Week 1 deliverable: project specification |
| `Week2.pdf` | Week 2 deliverable: data preparation, baseline and first results |
| `Week3.pdf` | Week 3 deliverable: new features, models, feature selection, comparison with the baseline, error analysis |
| `data/` | Downloaded data (created by the notebook, not on git) |
