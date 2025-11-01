# Django REST API Workshop - SkillBoost Event

A simple Django REST Framework project for learning API development.

## Project Overview

This project demonstrates building a RESTful API using Django and Django REST Framework. It includes a Todo application with full CRUD operations.

## Features

- ✅ Todo CRUD operations
- 🔐 User authentication
- 📝 RESTful API endpoints
- 🎯 Django REST Framework integration

## Installation

1. **Clone the repository**

   ```bash
   git clone https://github.com/aachraf94/django-workshop.git
   cd django_rest
   ```

2. **Create a virtual environment**

   ```bash
   python -m venv venv
   source venv/bin/activate  # Activate it On Mac/Linux
   venv\Scripts\activate     # Activate it On Windows
   ```

3. **Install dependencies**

   ```bash
   pip install django djangorestframework djangorestframework-simplejwt drf-spectacular
   ```

4. **Run migrations**

   ```bash
   python manage.py migrate
   ```

5. **Create a superuser**

   ```bash
   python manage.py createsuperuser
   ```

6. **Run the development server**
   ```bash
   python manage.py runserver
   ```

## API Endpoints

### Authentication
- `POST /api/register/` - Register a new user
- `POST /api/login/` - Login and get tokens
- `POST /api/token/` - Obtain JWT token pair
- `POST /api/token/refresh/` - Refresh access token
- `POST /api/token/verify/` - Verify token validity

### Users
- `GET /api/users/` - List all users
- `POST /api/users/` - Create a new user
- `GET /api/users/{id}/` - Retrieve a specific user
- `PUT /api/users/{id}/` - Update a user
- `DELETE /api/users/{id}/` - Delete a user

## Technologies Used

- Django
- Django REST Framework
- SQLite (default database)
- Python 3.x

## Workshop Goals

Learn how to:

- Set up a Django project
- Create models and serializers
- Build API views and viewsets
- Handle authentication
- Test API endpoints

## License

This project is for educational purposes as part of the SkillBoost Event workshop.
