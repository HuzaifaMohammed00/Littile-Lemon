# Little Lemon Django Practice Project

A Django restaurant-site learning project built as part of the Meta Back-End Developer Professional Certificate. It combines course-provided starter pages and assets with practice work on Django models, views, URL routing, templates, and the admin interface.

## Project scope

The repository is a course exercise, not a production restaurant service. The `restaurant/` app contains the project-specific models, views, and routes; `littlelemon/` contains the Django project configuration.

## Requirements

- Python 3
- Django and any additional packages listed in `requirements.txt`

## Run locally

```bash
git clone https://github.com/HuzaifaMohammed00/Littile-Lemon.git
cd Littile-Lemon

python -m venv .venv
# Linux/macOS
source .venv/bin/activate
# Windows PowerShell: .venv\\Scripts\\Activate.ps1

python -m pip install -r requirements.txt
python manage.py migrate
python manage.py runserver
```

Open `http://127.0.0.1:8000/` in a browser. Use the Django admin to create or manage menu records if needed:

```bash
python manage.py createsuperuser
```

## Main routes

- `/` — home page
- `/about/` — about page
- `/book/` — booking page
- `/menu/` — menu listing
- `/menu_item/<id>/` — menu item detail page

## Learning focus

The project demonstrates Django's ORM, migrations, admin integration, request handling, URL patterns, template inheritance, and dynamic template content. Course-provided starter material is retained alongside the work completed for the exercise.
