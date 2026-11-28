# 💼 Job Board

A job board web app built with Django and Django REST Framework. Companies post jobs and candidates apply, with search, filters and a blog.

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white) ![Django](https://img.shields.io/badge/Django-092E20?style=for-the-badge&logo=django&logoColor=white) ![SQLite](https://img.shields.io/badge/SQLite-003B57?style=for-the-badge&logo=sqlite&logoColor=white)

## ✨ Features

- Job listings with title, location, type, salary, vacancy, category and experience
- Post a job and apply for a job (CV upload)
- Filter jobs with django-filter
- Job details page with a Google Maps location
- Accounts with user profiles
- Contact page
- Blog with categories, tags, search and recent posts
- REST API with Django REST Framework

## 🧰 Tech Stack

| Area | Used |
|---|---|
| Backend | Django, Django REST Framework, django-filter |
| Database | SQLite (development) |
| Frontend | Django templates, HTML, CSS, JS |

## 🗂️ Project Structure

```
accounts/   # Profiles and auth
job/        # Jobs, categories, applications, API
blog/       # Posts, categories, tags
contact/    # Contact form
home/       # Landing page
project/    # Settings and URLs
```

## 🚀 Getting Started

```bash
git clone https://github.com/Osama0habib/Job-Board.git
cd Job-Board
python -m venv venv && source venv/bin/activate
pip install django djangorestframework django-filter pillow
cp .env.example .env   # then fill in the values
python manage.py migrate
python manage.py createsuperuser
python manage.py runserver
```

## 🔑 Configuration

Secrets are read from environment variables (see `.env.example`):

| Variable | Purpose |
|---|---|
| `DJANGO_SECRET_KEY` | Django secret key |
| `DJANGO_DEBUG` | `True` for local development |
| `EMAIL_HOST_PASSWORD` | SMTP password (Gmail App Password) |

Put your own Google Maps key in `job/templates/job/job_detail.html`.

## 👨‍💻 Author

**Osama Habib**, Flutter & mobile developer

[![GitHub](https://img.shields.io/badge/GitHub-Osama0habib-181717?style=flat&logo=github)](https://github.com/Osama0habib)
