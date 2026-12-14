
# Django Group Allocation System — Portfolio

## Project Overview

A collaborative software engineering project developed at King's College London in 2026.

The system automatically allocates students into groups based on configurable policies, including team size, academic attainment and demographic diversity.

[![Website Homepage](https://github.com/user-attachments/assets/f422309c-e7e4-400c-a52c-055853aea86c)](https://teamdingo.pythonanywhere.com)

**[Visit Live Website](https://teamdingo.pythonanywhere.com)**

## Key Features

- Automated student group allocation.
- Configurable hard and soft allocation constraints.
- CSV data import and validation.
- Allocation history and policy snapshots.
- Visual identification of rule violations and warnings.
- CSV export of allocation results.
- User authentication and project management.

## Technical Implementation

### Group Allocation Algorithm

The system combines greedy allocation and iterative student swapping to improve group assignments while satisfying mandatory constraints and minimising soft constraint violations.

### Backend Development

Django manages application logic, database models, student records, allocation policies and historical allocation results.

### Data Validation

The system validates imported CSV files, identifies missing or inconsistent data, and provides detailed feedback to users.

## My Contributions

- Developed database models for allocation runs and team results.
- Implemented backend logic for executing and saving allocation results.
- Developed allocation result pages and CSV export functionality.
- Implemented visual warnings for allocation rule violations.
- Developed cohort summaries and paginated student tables.
- Implemented responsive interface improvements.
- Developed automated tests for backend functionality and data presentation.

## Technology Stack

- Python
- Django
- SQLite
- HTML and CSS
- Git and GitHub
- PythonAnywhere

## Project Availability

This repository serves as a public portfolio showcasing the project's functionality and my individual contributions.

The original coursework source code remains private to respect academic integrity and collaborative ownership.
