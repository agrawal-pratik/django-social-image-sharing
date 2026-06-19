# Django Social Image Sharing Platform

A full-featured social media web application built with Django that allows users to authenticate, bookmark images from external websites, like/dislike the image , follow other users, and interact through a social activity stream of what's currently happening.

This project was developed by implementing and extending the concepts from Chapters 4–7 of *Django 5 By Example*.

---

## Features

### Authentication & User Management
- User Registration
- User Login & Logout
- Password Change & Reset
- User Profile Management
- Custom Profile Model
- Custom Authentication Backend
- Django Messages Framework

### Social Authentication
- Google OAuth2 Login
- Automatic Profile Creation for Social Users
- HTTPS Development Server Support

### Image Sharing Platform
- Bookmark Images from External Websites
- JavaScript Bookmarklet
- Image Upload & Storage
- Image Thumbnails
- Image Detail Pages
- Many-to-Many Relationships

### Social Features
- Follow / Unfollow Users
- User Activity Stream
- User Profiles
- Social Interaction System

### AJAX & JavaScript Features
- Fetch API Integration
- Asynchronous Like System
- Dynamic User Actions
- Infinite Scroll Pagination

### Additional Enhancements
- Image View Tracking
- Optimized QuerySets
- Django Debug Toolbar Integration

---

## Tech Stack

### Backend
- Python 3
- Django 5

### Frontend
- HTML5
- CSS3
- JavaScript (ES6)

### Database
- SQLite

### Authentication
- Django Authentication Framework
- Google OAuth2

### Third-Party Packages
- Pillow
- Requests
- easy-thumbnails
- social-auth-app-django
- django-extensions

---

## Project Structure

```text
Building-a-Social-Website/
│
├── account/
├── images/
├── actions/
├── bookmarks/
├── static/
├── media/
├── templates/
├── manage.py
├── requirements.txt
└── README.md
```

---

## Installation

### Clone Repository

```bash
git clone https://github.com/your-username/django-social-image-sharing.git
cd django-social-image-sharing
```

### Create Virtual Environment

```bash
python -m venv venv
```

### Activate Environment

Windows:

```bash
venv\Scripts\activate
```

Linux/Mac:

```bash
source venv/bin/activate
```

### Install Dependencies

```bash
pip install -r requirements.txt
```

### Apply Migrations

```bash
python manage.py makemigrations
python manage.py migrate
```

### Create Superuser

```bash
python manage.py createsuperuser
```

### Run Server

```bash
python manage.py runserver
```

---

## Learning Outcomes

Through this project I gained practical experience with:

- Django Authentication System
- OAuth2 Authentication
- Model Relationships
- Custom User Profiles
- AJAX with Fetch API
- JavaScript Bookmarklets
- Infinite Scrolling
- Activity Streams
- Django Signals
- Query Optimization
- Media File Handling
- Social Networking Features

---

## Screenshots

### User Login
<img src="screenshots/login-page.png" width="800">

### Dashboard
<img src="screenshots/dashboard.png" width="800">

### User Images
<img src="screenshots/image-page.png" width="800">

### User Profile
<img src="screenshots/profile-page.png" width="800">
---

## Future Improvements

- Redis Integration
- Real-Time Notifications
- Chat System
- REST API
- Docker Deployment
- Production Deployment

---

## Author

Pratik Agrawal

B.Tech CSE Student
SOA University
