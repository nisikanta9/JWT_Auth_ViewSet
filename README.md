# JWT Auth + ViewSet (Django REST Framework)

A small study/training project demonstrating **JWT authentication** and **DRF ViewSets**
for a simple `Employee` CRUD API.

## Tech Stack

- Django
- Django REST Framework
- djangorestframework-simplejwt (JWT authentication)
- python-dotenv (environment variables)
- SQLite (default database)

## Project Structure

```
withrestc4/          # Django project (settings, urls)
testapp/             # App with Employee model, serializer, ViewSet
manage.py
requirements.txt
.env.example         # Sample environment file
```

## Setup

1. Clone the repository:

   ```bash
   git clone <your-repo-url>
   cd JWT_Auth_ViewSet
   ```

2. Create and activate a virtual environment:

   ```bash
   python -m venv venv
   # Windows
   venv\Scripts\activate
   # macOS / Linux
   source venv/bin/activate
   ```

3. Install dependencies:

   ```bash
   pip install -r requirements.txt
   ```

4. Create your `.env` file from the example and set a `SECRET_KEY`:

   ```bash
   copy .env.example .env      # Windows
   # cp .env.example .env      # macOS / Linux
   ```

5. Apply migrations:

   ```bash
   python manage.py migrate
   ```

6. Create a superuser (needed to obtain JWT / use the API):

   ```bash
   python manage.py createsuperuser
   ```

7. Run the development server:

   ```bash
   python manage.py runserver
   ```

## API Endpoints

| Method | Endpoint | Description |
| ------ | -------- | ----------- |
| POST | `/api/token/` | Obtain access + refresh token (username & password) |
| POST | `/api/token/refresh/` | Refresh an access token |
| GET | `/api/` | List all employees |
| POST | `/api/` | Create an employee |
| GET | `/api/{id}/` | Retrieve an employee |
| PUT | `/api/{id}/` | Update an employee |
| PATCH | `/api/{id}/` | Partial update an employee |
| DELETE | `/api/{id}/` | Delete an employee |
| POST | `/api/generate_token_manually/` | Manually generate tokens for the current user |
| GET | `/admin/` | Django admin |

## Authentication Flow

1. Obtain a token:

   ```bash
   curl -X POST http://127.0.0.1:8000/api/token/ \
     -H "Content-Type: application/json" \
     -d "{\"username\": \"youruser\", \"password\": \"yourpass\"}"
   ```

2. Use the access token on protected endpoints:

   ```bash
   curl http://127.0.0.1:8000/api/ \
     -H "Authorization: Bearer <access_token>"
   ```

3. Refresh an expired access token:

   ```bash
   curl -X POST http://127.0.0.1:8000/api/token/refresh/ \
     -H "Content-Type: application/json" \
     -d "{\"refresh\": \"<refresh_token>\"}"
   ```

## Notes

- Access tokens expire in **5 minutes**, refresh tokens in **1 day** (see `SIMPLE_JWT` in `withrestc4/settings.py`).
- The API requires authentication by default (`IsAuthenticated`) and uses `JWTAuthentication`.
- `.env` is gitignored — never commit your real `SECRET_KEY`.
- This project is for learning/demonstration purposes only.
