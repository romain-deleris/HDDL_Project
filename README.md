# How much context does a Transformer use?

Projet HDDL (INSA Toulouse, 5A, 2026–2027) : une courte démarche de recherche en deep learning.

> **Question ouverte :** *How much context does a Transformer use?*
>
> ** un model (gpt2), que du texte
> **Sous-question retenue :** 
>
> 

## Équipe

Deleris Romain : Impact de la taille du model sur la réponse et contexte conservé
Tirard Thomas : détail du contexte et variation de l'ordre 
Taffet Valentino : Taille du contexte utilisée (brouiller tokens lointain)

## Structure du dépôt

```
.
├── docs/                      # Articles de référence (PDF) + index docs/README.md
├── notebook_principal.ipynb   # Version finale : le travail validé y est rassemblé
├── notebook_romain.ipynb      # Brouillon de Romain
├── notebook_tirard.ipynb      # Brouillon de Thomas
├── notebook_valentino.ipynb   # Brouillon de Valentino
├── pyproject.toml             # Dépendances (gérées par uv)
├── uv.lock                    # Versions figées pour la reproductibilité
└── Executive_Summary.pdf      # Synthèse de 2 pages (à rendre avant le 22-01-2027)
```

**Organisation :** chacun ne modifie que son propre notebook, ce qui évite les conflits Git. Ce qui est validé est ensuite recopié dans `notebook_principal.ipynb`, de préférence par une seule personne à la fois.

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

## Revue de littérature

Les PDF sont dans [docs/](docs/), voir [docs/README.md](docs/README.md).

- Vaswani et al., 2017, *Attention Is All You Need* : architecture Transformer et attention.
- Radford et al., 2019, *Language Models are Unsupervised Multitask Learners* : GPT-2, le modèle étudié.
- Khandelwal et al., 2018, *Sharp Nearby, Fuzzy Far Away: How Neural Language Models Use Context* : contexte disponible vs utilisé, protocole de perturbation.
