# Study Helper

A Django web app for students: notes, a calendar, and study-session tracking. Built by a five-person team for Intro to Software Engineering at the University of Nebraska at Omaha (Spring 2026) and deployed on an AWS EC2 Linux server during development.

## My contributions

- Built the sign-up and login pages, home dashboard, account page, and study-session tracking (Django models, views and templates)
- Deployed and tested builds on our AWS EC2 instance over SSH
- My commits appear under my earlier GitHub account, **JDRosales**

## Features

- **Accounts:** sign up, log in, and log out with Django's authentication system
- **Dashboard:** one home page linking to every tool
- **Notes:** create, edit and delete notes, organized into sections
- **Calendar:** create, edit and delete events
- **Study hours:** tracks time from login to logout and shows a summary on the account page

## Tech stack

Python · Django · SQLite · Bootstrap · JavaScript · AWS EC2 · Linux · Git and GitHub

## Run it locally

```bash
git clone https://github.com/JDelgadoRosales/Study-Helper.git
cd Study-Helper
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt
export DJANGO_DEBUG=True
python manage.py migrate
python manage.py runserver
```

Then open http://127.0.0.1:8000.

Settings come from environment variables: `DJANGO_SECRET_KEY`, `DJANGO_DEBUG` and `DJANGO_ALLOWED_HOSTS`. Set your own secret key before deploying anywhere public.

## Team

Built with Zachary Butsyak, Braedon Bowes, Rohith Odiseri and Scott Camero. Original repository: [zachButsyakDev/Study-Helper](https://github.com/zachButsyakDev/Study-Helper)
