# Django Forms, Data, and Security

## Module 7 Tutorial
Software Development Using Python
Ivy Tech Community College

## Project Overview
This project demonstrates a Django blog application
with forms, database management, authentication,
and security controls.

## Features
- Create, edit, publish, and delete blog posts.
- Manage unpublished drafts.
- User authentication and logout.
- Author-only post management.
- Comment submission and moderation.
- CSRF protection.
- Secret key protection.

## Installation

Install dependencies:

```bash
pip install -r requirements.txt
```

Apply database migrations:

```bash
python manage.py migrate
```

Create an administrator account:

```bash
python manage.py createsuperuser
```

Start the development server:

```bash
python manage.py runserver
```

Open http://127.0.0.1:8000/

## Security
Sensitive files and the local database are excluded
from version control. This project is configured
for local development, not production deployment.

## Tutorial References
- https://tutorial.djangogirls.org/en/
- https://tutorial-extensions.djangogirls.org/en/