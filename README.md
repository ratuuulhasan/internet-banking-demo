# Internet Banking Demo

A Django and Django REST Framework demo organized around online banking workflows. It is intended for local development with fictional data.

## Project layout

- [apps/](apps/) — modules for accounts, transactions, beneficiaries, bills, cards, loans, complaints, KYC, notifications, OTP, and auditing.
- [config/](config/) — Django settings and entry points.
- [requirements.txt](requirements.txt) — Python dependencies.

## Local setup

Create and activate a Python virtual environment, then install dependencies with `python -m pip install -r requirements.txt`. Review the settings in [config/](config/) and configure any database or service settings for your local environment before running:

```bash
python manage.py migrate
python manage.py runserver
```

Use only test credentials and fictional account data while exploring the demo.
