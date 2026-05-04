# Supply-Chain-Geography-Food-Security

## Project overview
This project analyzes whether countries farther from major maritime trade hubs show different food security outcomes, focusing on undernourishment and GDP context.

Core analysis currently lives in:
- `main.ipynb` (original notebook)
- `teamX.ipynb` (modular upgraded notebook with added audit, validation, and inference sections)

## Research focus
We investigate relationships among:
- Distance to nearest major port (`dist_to_nearest_port_km`)
- Prevalence of undernourishment (`latest_undernourishment`)
- GDP in current USD billions (`GDP_billions_USD`)

## Repository structure
- `data/`: raw and processed data files
- `main.ipynb`: original exploratory notebook
- `teamX.ipynb`: modular enhanced notebook (keeps original logic and adds rubric-oriented sections)
- `DATA_DICTIONARY.md`: dataset, column, and source notes
- `MODULAR_UPGRADE_PLAN.md`: independent module roadmap
- `requirements.txt`: Python dependencies for notebook execution

## Setup (reproducibility)
1. Create and activate a virtual environment.
2. Install dependencies:

```bash
pip install -r requirements.txt
```

3. Launch Jupyter:

```bash
jupyter notebook
```

4. Open either notebook:
- `main.ipynb` for original workflow
- `teamX.ipynb` for modular enhanced workflow

## Data loading behavior
All primary inputs are read from `data/`.

Current notebook-generated outputs may be written to repository root by existing cells. This behavior is preserved to avoid breaking prior analysis and can be standardized in a later module.

## Attribution and source status
- Dataset family claims (IMF / FAO / World Bank-style food indicators) are documented in `DATA_DICTIONARY.md`.
- Exact source URLs are marked as TODO where not yet verified.
- Natural Earth boundaries are loaded at runtime in notebook mapping cells.

## Current limitations
- Name-based country joins may drop unmatched records.
- Inference remains correlational and does not establish causality.
- Data provenance URLs need final verification and citation formatting.

## Next-step options
See `MODULAR_UPGRADE_PLAN.md` for independent modules that can be accepted individually without full refactor.
