# devops-practice

Учебный DevOps-стек: Django + PostgreSQL + Redis + Nginx

## Стек
- Django 4.x + Gunicorn
- PostgreSQL 15
- Redis 7
- Nginx

## Запуск

cp .env.example .env.dev
# заполни .env.dev реальными значениями

docker compose up -d --build
docker compose exec web python manage.py migrate
docker compose exec web python manage.py createsuperuser
