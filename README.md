# project-rag

Un prototype de Retrieval-Augmented Generation (RAG) en Python pour interroger un PDF de type CV à l’aide de LangChain, Ollama et Chroma.

## Description

Ce projet montre un flux de travail RAG complet :
- chargement d'un PDF depuis `pdfs/cv.pdf`
- découpage du texte en fragments
- création d'une base vectorielle persistante avec Chroma
- génération de réponses avec `ChatOllama`
- évaluation de la « groundedness » des réponses avec un second modèle

Le notebook principal est `rag.ipynb`.

## Fonctionnalités

- Extraction de texte depuis un PDF
- Embeddings via `OllamaEmbeddings`
- Recherche de passages pertinents avec `Chroma`
- Génération de réponses contextualisées avec `ChatOllama`
- Évaluation de la qualité RAG via un prompt de notation

## Prérequis

- Python 3.13 ou plus récent
- Ollama installé et accessible depuis votre environnement
- Un PDF dans `pdfs/cv.pdf`

## Installation

```bash
python -m venv .venv
source .venv/bin/activate
pip install chromadb>=1.5.9 langchain>=1.3.1 langchain-community>=0.4.1 langchain-ollama>=1.1.0 langchain-text-splitters>=1.1.2 pypdf>=6.12.0 python-dotenv>=1.2.2 tiktoken>=0.13.0
```

> Si vous utilisez `poetry` ou un autre outil de packaging, vous pouvez aussi ajouter les dépendances depuis `pyproject.toml`.

## Usage

1. Ouvrir `rag.ipynb` dans VS Code ou Jupyter Notebook.
2. Exécuter les cellules dans l’ordre.
3. Modifier `pdf_file` si vous souhaitez utiliser un autre PDF.
4. Poser vos questions avec la fonction `RAG(query)` définie dans le notebook.

### Exemple de requête

```python
response = RAG("Liste des compétences techniques de Mohamed Camara")
print(response)
```

## Structure du projet

- `rag.ipynb` : notebook principal avec le flux RAG
- `main.py` : script d'exemple (actuellement un placeholder)
- `pyproject.toml` : dépendances Python
- `pdfs/` : fichiers PDF source
- `store/` : base Chroma persistante
- `screenshots/` : captures d'écran du notebook

## À propos du notebook

Le notebook implémente :
- `PyPDFLoader` pour charger le PDF
- `RecursiveCharacterTextSplitter` pour découper le texte
- `Chroma` pour indexer et rechercher les chunks
- `OllamaEmbeddings` pour créer des embeddings
- `ChatOllama` pour générer les réponses
- Un prompt de type RAG qui limite l'LLM à répondre à partir du contexte récupéré
- Une fonction d'évaluation `evaluate(...)` pour noter la réponse en termes de pertinence et de grounding

## Captures d'écran

![Flux de travail RAG](screenshots/00.png)

![Recherche et contexte](screenshots/01.png)

![Évaluation des réponses](screenshots/02.png)

## Notes

- `main.py` est pour l'instant un point d'entrée minimal et ne contient pas le flux RAG complet.
- Si vous souhaitez rendre le projet exécutable en script, vous pouvez reprendre la logique du notebook et la transformer en fonctions Python.
- La base `store/` est persistante : elle conserve l'index Chroma entre les exécutions.
