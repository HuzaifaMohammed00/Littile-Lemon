# Little Lemon Web Application (Django Practice Lab)

A Django-based restaurant web application built as a hands-on lab within the **Meta Back-End Developer Professional Certificate** on Coursera. This repository demonstrates database modeling, dynamic view rendering, URL routing, and template inheritance on top of a provided starter template.

> **Note:** This is a learning project. It is built on a course starter codebase, and the sections below clearly separate what was provided from what I implemented.

---

## Project Scope & Attribution

### Provided in the Starter Codebase
- Static assets (`CSS` stylesheets, color schemes, images, and static configurations)
- Base layout structure (`base.html` and footer components)
- Pre-built static/starter pages: **Home**, **About**, and **Book / Reservations**

### Implemented by Me
1. **Database Modeling & Admin Integration (`models.py` & `admin.py`)**
   - Created the `Menu` model with fields for `name`, `price`, and `description`.
   - Generated and applied database migrations (`makemigrations` & `migrate`).
   - Registered the `Menu` model in the Django Admin panel and populated sample menu items.

2. **Views & Dynamic Data Retrieval (`views.py`)**
   - Implemented the `menu` view to query all records from the `Menu` model, pass them via a context dictionary, and render the menu listing.
   - Implemented the `display_menu_item` view, which accepts an integer primary key (`pk`) and retrieves the specific item using `Menu.objects.get(pk=pk)`.

3. **URL Routing (`urls.py`)**
   - Configured routes for the main menu page and a dynamic integer path parameter (`<int:pk>`) linking each dish to its detail page.

4. **Templates & Inheritance (`menu.html` & `menu_item.html`)**
   - Built `menu.html`, extending `base.html`, to loop over menu items (`{% for %}`) and display each item's name, price, and a link to its detail page.
   - Built `menu_item.html`, extending `base.html` and using `{% load static %}`, to display the selected item's name, description, price, image, and navigation links back to Home and Menu.

---

## Tech Stack
- **Backend:** Python, Django
- **Database:** SQLite (Django ORM)
- **Frontend:** HTML5, CSS3, Django Template Language (DTL)

---

## Setup & Local Run

```bash
# 1. Clone the repository
git clone https://github.com/HuzaifaMohammed00/<Litile Lemon>.git
cd <Litile Lemon>

# 2. Create and activate a virtual environment
python -m venv venv
source venv/bin/activate        # On Windows: venv\Scripts\activate

# 3. Install dependencies
pip install -r requirements.txt

# 4. Apply migrations
python manage.py migrate

# 5. Create an admin user
python manage.py createsuperuser

# 6. Run the development server
python manage.py runserver
```

## Usage

The database starts empty, so add some dishes first:

1. Open `http://127.0.0.1:8000/admin/` and log in with the superuser you created.
2. Add a few items under **Menu**.
3. Visit the menu page at `http://127.0.0.1:8000/menu/` and click any dish to see its detail page (`/menu/<pk>/`).

---

## Author

**Huzaifa Mohammed** — [GitHub](https://github.com/HuzaifaMohammed00)