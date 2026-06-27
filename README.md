# scripts-cp

Runnable **scripts, notebooks, and visualizations** for competitive programming and
math/algorithm exploration — tooling that both I and AI agents can use to generate plots,
animations, and interactive demos that build intuition.

Unlike the prose-based repos, this one is *executable*: things you run to produce a
visualization, explore a concept, or render an algorithm in action.

## How this fits with my other repos

- **[archive-cp](../archive-cp)** — solutions to actual contest problems.
- **[reference-cp](../reference-cp)** — canonical algorithm / data-structure / language reference.
- **[brain-cp](../brain-cp)** — personal learnings and intuition.
- **scripts-cp** (this repo) — *executable tooling*: scripts, notebooks, and visualizations.

Rule of thumb: if it's something you **run** (a script, a notebook, an interactive viz), it
belongs here. Prose explanations live in `reference-cp`; personal insights live in `brain-cp`.

## Layout

| Directory | Contents |
|-----------|----------|
| `notebooks/` | Jupyter notebooks (e.g. `network_vis.ipynb`, `polar_plots.ipynb`) |
| `scripts/` | Standalone Python scripts — matplotlib animations, Streamlit apps, etc. |

### Current contents

- `notebooks/network_vis.ipynb` — network-graph visualization (e.g. network-flow algorithms).
- `notebooks/polar_plots.ipynb` — polar plotting experiments.
- `scripts/network_webapp.py` — Streamlit app that steps through network-flow iterations
  (`streamlit run scripts/network_webapp.py`).
- `scripts/plots.py` — matplotlib animation of complex-exponential curves.
- `scripts/rotating_vectors.py` — matplotlib animation of a rotating vector.

## Setup

```sh
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt   # numpy, matplotlib, streamlit, etc.
```
