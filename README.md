# Learning Django

This repository contains a small Django project used for learning and examples. It includes project settings, example apps, templates, and static files.

## Prerequisites
- Python 3.8+
- pip
- virtualenv (recommended)

## Setup
1. Create and activate a virtual environment:
   python -m venv .venv
   .\.venv\Scripts\Activate.ps1  # PowerShell
2. Install dependencies:
   pip install -r requirements.txt
3. Apply migrations and run the development server:
   python manage.py migrate
   python manage.py runserver

## Project structure
- project/ — Django project settings
- recipes/ — example app
- base_templates, base_static — shared templates and static assets

## Notes
This project is intended for local experimentation and learning. Contributions and improvements are welcome.