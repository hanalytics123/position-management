# Developing a Python Workflow to Address Position Management Challenges

Python workflow for preparing the monthly Positions Report, with validation, testing and handover documentation.

### Business Challenge
- The business faces a build-up of duplicate, outdated and unexplained open positions in it's HR database, partly caused by recruitment processes creating new positions rather than reusing existing ones. However, some unoccupied positions must legitimately remain open, such as those held for employees on attachment or used for parental leave cover. 
- Information spread across HR, recruitment and Finance systems make these distinctions difficult and time-consuming to establish. This reduces confidence in vacancy figures and makes it harder to reconcile the organisational structure with budgeted headcount, affecting workforce planning and cost management.

### Python-based Solution
A Python workflow will help to address this challenge by consolidating data from multiple HR and recruitment systems and automatically identifying and categorising vacant positions based on agreed business rules. It will produce a structured review workbook which will allow HR and Finance to identify positions requiring investigation, make informed keep-or-close decisions, and improve the accuracy of workforce and headcount reporting.

### Tools & Technologies
- Language: Python (v3.12)
- Core Packages: ```pandas``` ```openpyxl```
- Code Assistance: GPT-6.1 (used for debugging and code scaffolding)

### Reproducibility
All scripts and notebooks contained in the directory are fully reproducible.

Documentation on how to run the code can be found in the ```docs/``` directory.

### Repository Structure
```
📁 scripts/
📁 notebooks/
📁 docs/          # Documentation including workflow and rules
📄 .gitignore     # Files and folders excluded from version control
📄 README.md      # Project overview
```
*All data, outputs, audit files and associated file paths are excluded from this repository*
