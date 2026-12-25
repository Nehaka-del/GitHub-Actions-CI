
# GitHub Actions — Continuous Integration Pipeline

A Python-based project demonstrating continuous integration and automated unit testing using GitHub Actions.

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=for-the-badge&logo=githubactions&logoColor=white)
![DevOps](https://img.shields.io/badge/DevOps-CI%2FCD-orange?style=for-the-badge)

## Overview

This project demonstrates how automated continuous integration workflows help developers identify software defects early by executing tests whenever configured repository events occur.

A Python calculator application is used to demonstrate automated testing and workflow execution.

## Objectives

- Understand continuous integration fundamentals.
- Configure GitHub Actions workflows.
- Execute automated Python unit tests.
- Identify code defects through automated validation.
- Understand Git-based development workflows.

## CI Workflow

```mermaid
flowchart TD
    A[Developer Updates Code] --> B[Push to GitHub]
    B --> C[GitHub Actions Workflow]
    C --> D[Checkout Repository]
    D --> E[Configure Python Environment]
    E --> F[Install Dependencies]
    F --> G[Execute Unit Tests]
    G --> H{Tests Passed?}
    H -->|Yes| I[Successful Workflow]
    H -->|No| J[Failed Workflow]
    J --> K[Fix Code]
    K --> B
```

## Technology Stack

- Python
- Git
- GitHub
- GitHub Actions
- YAML
- Automated unit testing

## Repository Structure

```text
GitHub-Actions-CI/
├── .github/
│   └── workflows/
├── calculator.py
├── test_calculator.py
├── requirements.txt
├── .gitignore
└── README.md
```

## Getting Started

Clone the repository:

```bash
git clone https://github.com/Nehaka-del/GitHub-Actions-CI.git
cd GitHub-Actions-CI
```

Install dependencies:

```bash
pip install -r requirements.txt
```

Review the test file and GitHub Actions workflow configuration for the project's test execution command.

## View Workflow Results

1. Open the repository on GitHub.
2. Navigate to the Actions tab.
3. Select a workflow run.
4. Inspect the build and test execution logs.

## Learning Outcomes

- Continuous integration principles
- Automated testing
- Workflow configuration using YAML
- Software debugging
- Git and GitHub collaboration

## Future Enhancements

- Code coverage reporting
- Automated linting
- Multiple Python version testing
- Continuous delivery integration

## Author

[Neha K A](https://github.com/Nehaka-del)
