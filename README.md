# RAG Reliability Lab

**Project Status: Work in Progress**

## Overview

This project aims to build a reproducible framework for evaluating the reliability, robustness, and performance of Retrieval-Augmented Generation (RAG) systems under normal and degraded evidence conditions.

## Objectives

- Build a baseline RAG pipeline.
- Evaluate retrieval and generation performance separately.
- Compare two embedding models.
- Investigate missing, irrelevant, and contradictory evidence.
- Evaluate hallucination, citation accuracy, and abstention.
- Implement an automated regression gate and offline tests.

## Technology Stack

- Python
- PyTorch
- Hugging Face Transformers
- Sentence Transformers
- FAISS
- SQuAD 2.0
- Qwen3-4B-Instruct-2507
- Kaggle Notebooks
- GitHub Actions

## Development Status

- [ ] Project setup and configuration
- [ ] Dataset preparation
- [ ] Baseline retrieval pipeline
- [ ] Generation and abstention
- [ ] Evidence failure experiments
- [ ] Embedding model comparison
- [ ] Regression gate
- [ ] Automated testing
- [ ] Results and documentation

## Execution Environment

Model inference and experiments will be conducted on Kaggle.
Local development, documentation, and lightweight testing
will be performed using VS Code.

## License

MIT License

---

This project is currently under active development.
Experimental results and detailed documentation will be
added as implementation progresses.