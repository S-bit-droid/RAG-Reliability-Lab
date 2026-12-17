# RAG Reliability Lab

**Status: Work in Progress**

## About the Project

This project focuses on understanding how well Retrieval-Augmented Generation (RAG) systems perform under different conditions. The goal is to identify where these systems fail, how they handle incomplete or misleading information, and what affects the quality of their responses.

Rather than simply building a RAG pipeline, this project focuses on evaluating its performance through controlled experiments.

## Objectives

- Build a baseline RAG pipeline.
- Evaluate retrieval and generation performance separately.
- Compare two embedding models under the same experimental settings.
- Test how the system handles missing, irrelevant, and contradictory information.
- Evaluate answer accuracy, citation accuracy, and the ability to abstain when sufficient evidence is unavailable.
- Implement automated tests and a regression gate to detect performance degradation.

## Technology Stack

| Component                  | Technology                            |
| -------------------------- | ------------------------------------- |
| Programming language       | Python                                |
| Dataset                    | SQuAD 2.0                             |
| Baseline embedding model   | all-MiniLM-L6-v2                      |
| Comparison embedding model | BGE-small-en-v1.5                     |
| Generator                  | Qwen3-4B-Instruct-2507                |
| Vector search              | FAISS                                 |
| Model inference            | PyTorch and Hugging Face Transformers |
| Testing                    | Pytest                                |
| Automation                 | GitHub Actions                        |
| Execution environment      | Kaggle Notebooks                      |

## Development Progress

- [ ] Project setup and configuration
- [ ] Dataset preparation
- [ ] Baseline retrieval pipeline
- [ ] Answer generation and abstention
- [ ] Evidence failure experiments
- [ ] Embedding model comparison
- [ ] Regression gate
- [ ] Automated testing
- [ ] Results and documentation

## Development Environment

Model inference and experiments will run on Kaggle using GPU acceleration where required. Local development, code organization, documentation, and lightweight testing will be carried out using VS Code.

## Current Status

The project is currently under development. Experimental results, performance comparisons, implementation details, and limitations will be added as each phase is completed.
