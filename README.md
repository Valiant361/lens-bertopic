# Lens-BERTopic

Discover technology topics in Lens patent abstracts using BERTopic.
The notebook instructions are in Persian.

## Features
- Accepts a Lens CSV export (or a ZIP containing it)
- Embeddings with all-MiniLM-L6-v2, clustering with UMAP + HDBSCAN
- Topic hierarchy and word clouds
- Downloadable ZIP of results

## Usage
Open `Lens-BERTopic.ipynb` in Google Colab, choose Runtime → Run all, and upload your file.

## Data
Patent data is not included. Export your own from Lens.org.

## Status
Under development.

## License
MIT

## Roadmap
- Stratified sampling for large patent datasets
- Batch topic assignment for millions of patents
- Representativeness and stability checks
