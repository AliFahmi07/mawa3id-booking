# Mawa3id

Mawa3id ("appointments" in Arabic) is a booking platform built with Django. Clients find local businesses, book open time slots and leave reviews. Business owners manage their services, availability and bookings from one dashboard.

It was built by a team of four as a portfolio project.

![Client home page listing businesses with a category filter](docs/screenshots/client-home.png)

## Features

**Clients**
- Browse businesses and filter them by category
- Book and cancel appointments
- Leave ratings and reviews
- Post a job request with a price for businesses to accept

**Business owners**
- Create a business profile and list services
- Open and manage time slots
- See bookings on a monthly calendar, along with reviews and accepted jobs
- Sync bookings to Google Calendar when signed in with Google (optional)

## Screenshots

| Business dashboard | Bookings calendar |
| --- | --- |
| ![Business dashboard](docs/screenshots/business-dashboard.png) | ![Bookings calendar](docs/screenshots/bookings-calendar.png) |
| **Time slots** | **Job posts** |
| ![Time slots](docs/screenshots/time-slots.png) | ![Job posts](docs/screenshots/job-posts.png) |

## Built with

Python, Django 6, PostgreSQL, Django templates, HTML and CSS. Google sign-in uses django-allauth, and calendar sync uses the Google Calendar API.

## Run it locally

You need Python 3.14, [Pipenv](https://pipenv.pypa.io/) and PostgreSQL.

1. Clone the repo and install the dependencies:

   ```bash
   git clone https://github.com/AliFahmi07/mawa3id-booking.git
   cd mawa3id-booking
   pipenv install
   pipenv shell
   cd mawa3id
   ```

2. Copy the example settings file, then fill in your database details:

   ```bash
   cp .env.example .env
   ```

   Generate a value for `DJANGO_SECRET_KEY` with:

   ```bash
   python -c "import secrets; print(secrets.token_urlsafe(50))"
   ```

3. Create an empty PostgreSQL database matching your `.env`, then set up the tables and start the app:

   ```bash
   python manage.py migrate
   python manage.py runserver
   ```

4. Open http://127.0.0.1:8000.

Google sign-in is optional. To use it, add a Google social application with your own OAuth client in the Django admin.

## Team

- [Ali Fahmi](https://github.com/AliFahmi07)
- [Ali Shamlooh](https://github.com/Ali19Shamlooh)
- [Ammar Shabib](https://github.com/ammarys-w)
- [Abdulla Khamis](https://github.com/3bdulla03)

This project is for educational and portfolio purposes.
