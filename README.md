# How much context does a Transformer use?

Projet HDDL (INSA Toulouse, 5A, 2026–2027) : une courte démarche de recherche en deep learning.

> **Question ouverte :** *How much context does a Transformer use?*
>
> **Sous-question retenue :** _à définir_
>
> **Hypothèse falsifiable :** _à définir_

## Équipe

Deleris Romain
Tirard Thomas
Taffet Valentino

## Structure du dépôt

```
.
├── configs/              # Configurations YAML des expériences (une par run)
├── data/                 # Données locales (ignorées par Git)
├── docs/
│   └── papers/           # Notes de lecture (PDF ignorés par Git)
├── notebooks/            # Exploration et figures
├── results/
│   ├── figures/          # Figures finales (versionnées)
│   └── raw/              # Sorties brutes des runs (ignorées par Git)
├── scripts/              # Points d'entrée des expériences
├── src/context_usage/    # Code réutilisable (paquet Python)
├── tests/                # Tests unitaires
├── pyproject.toml        # Dépendances (gérées par uv)
├── uv.lock               # Versions figées pour la reproductibilité
└── Executive_Summary.pdf # Synthèse de 2 pages (à rendre avant le 22-01-2027)
```

## Installation

Le projet utilise [uv](https://docs.astral.sh/uv/) avec Python 3.11.

```bash
# Installer uv (une seule fois)
# Windows : powershell -c "irm https://astral.sh/uv/install.ps1 | iex"
# Linux/macOS : curl -LsSf https://astral.sh/uv/install.sh | sh

git clone <url-du-depot>
cd HDDL_Project
uv sync            # crée .venv et installe les versions exactes de uv.lock
```

Ajouter une dépendance : `uv add <paquet>` (met à jour `pyproject.toml` et `uv.lock`, à committer ensemble).

> **GPU :** sous Linux, `torch` depuis PyPI inclut CUDA. Sous Windows, l'installation par défaut est CPU uniquement ; pour les runs coûteux, utiliser Colab ou une machine Linux avec GPU.

## Reproduire les résultats

```bash
uv run python scripts/<experience>.py --config configs/default.yaml
uv run pytest      # tests
uv run ruff check . # lint
```

## Revue de littérature (pistes)

- Khandelwal et al., 2018, *Sharp Nearby, Fuzzy Far Away: How Neural Language Models Use Context* (LSTM ; protocole de perturbation du contexte).
- Sun et al., 2021, *Do Long-Range Language Models Actually Use Long-Range Context?*
- Press et al., 2021, *Shortformer: Better Language Modeling using Shorter Inputs*.
- Press et al., 2022, *Train Short, Test Long: Attention with Linear Biases (ALiBi)*.
- Liu et al., 2023, *Lost in the Middle: How Language Models Use Long Contexts*.
- Olsson et al., 2022, *In-context Learning and Induction Heads*.
- Hsieh et al., 2024, *RULER: What's the Real Context Size of Your Long-Context Language Models?*


