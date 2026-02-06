# LearnEase Backend

A comprehensive real-time learning management system built with Django and Django Channels, designed to facilitate interactive online classrooms with video conferencing, collaborative whiteboards, document sharing, and live activities.

## Overview

LearnEase Backend is a robust API server that powers an interactive e-learning platform. It provides real-time communication capabilities through WebSockets, enabling seamless collaboration between lecturers and students in virtual classrooms. The system supports multiple concurrent classrooms with features like live video calls, interactive whiteboards, document sharing, real-time messaging, and teaching activities with instant feedback.

The backend is built with a modular architecture, separating concerns into distinct Django apps for authentication, user management, classroom operations, messaging, documents, whiteboards, activities, and video calls. This design ensures scalability, maintainability, and easy feature extension.

## Features

### Core Functionality
- **User Authentication & Authorization**: Secure JWT-based authentication with email verification
- **Classroom Management**: Create and manage virtual classrooms with participant roles (lecturer/student)
- **Real-time Messaging**: WebSocket-based instant messaging within classrooms
- **Document Sharing**: Upload, share, and manage learning materials and resources
- **Interactive Whiteboard**: Collaborative drawing and annotation tools for visual learning
- **Video Conferencing**: Real-time video and audio communication with screen sharing capabilities
- **Teaching Activities**: Interactive quizzes, polls, and activities with live response tracking
- **Participant Management**: Control classroom access, track active participants, and manage permissions

### Technical Features
- RESTful API endpoints for all major operations
- WebSocket connections for real-time features
- PostgreSQL database for reliable data persistence
- CORS support for cross-origin requests
- Media file handling for profile pictures and documents
- Email notifications for account verification

## Tech Stack

### Backend Framework
- **Django 4.2.4**: High-level Python web framework
- **Django REST Framework 3.14.0**: Powerful toolkit for building Web APIs
- **Django Channels 4.0.0**: Extends Django to handle WebSockets and async protocols

### Database
- **PostgreSQL**: Primary relational database
- **psycopg2-binary 2.9.7**: PostgreSQL adapter for Python

### Authentication & Security
- **djangorestframework-simplejwt 5.3.0**: JSON Web Token authentication
- **django-cors-headers 4.2.0**: Cross-Origin Resource Sharing support

### Real-time Communication
- **Daphne 4.0.0**: ASGI server for Django Channels
- **channels-redis 4.1.0**: Redis channel layer backend for Channels

### Additional Libraries
- **Pillow 10.0.0**: Image processing for profile pictures and media
- **django-environ 0.10.0**: Environment variable management

## Project Structure

```
LearnEase-Server/
├── Activities/              # Teaching activities, quizzes, and polls
│   ├── consumer.py         # WebSocket consumer for real-time activities
│   ├── models.py           # Activity, Question, Response models
│   ├── serializers.py      # API serializers
│   ├── views.py            # API views
│   └── routing.py          # WebSocket routing
├── Auth/                    # Authentication and authorization
│   ├── models.py           # Email verification models
│   ├── views.py            # Login, register, verify endpoints
│   └── middleware.py       # Custom authentication middleware
├── ClassRoom/               # Classroom management
│   ├── consumer.py         # WebSocket consumer for classroom events
│   ├── models.py           # ClassRoom, Participants, Topic models
│   ├── serializers.py      # API serializers
│   ├── views.py            # Classroom CRUD operations
│   └── signals.py          # Django signals for classroom events
├── Documents/               # Document sharing and management
│   ├── consumer.py         # WebSocket consumer for document updates
│   ├── models.py           # Document models
│   └── views.py            # Document upload and retrieval
├── Messages/                # Real-time messaging
│   ├── consumer.py         # WebSocket consumer for chat
│   ├── models.py           # Message models
│   └── views.py            # Message history endpoints
├── Users/                   # User management
│   ├── models.py           # Custom User model
│   ├── serializers.py      # User serializers
│   └── views.py            # User profile operations
├── VideoCall/               # Video conferencing
│   ├── consumer.py         # WebSocket consumer for WebRTC signaling
│   └── routing.py          # WebSocket routing
├── Whiteboard/              # Collaborative whiteboard
│   ├── consumer.py         # WebSocket consumer for drawing events
│   ├── models.py           # Whiteboard state models
│   └── views.py            # Whiteboard operations
├── learn_ease_backend/      # Project configuration
│   ├── settings.py         # Django settings
│   ├── urls.py             # URL routing
│   ├── asgi.py             # ASGI configuration
│   └── routing.py          # WebSocket routing configuration
├── templates/               # Email templates
├── manage.py               # Django management script
└── requirements.txt        # Python dependencies
```

## Installation and Setup

### Prerequisites
- Python 3.8 or higher
- PostgreSQL database server
- Redis server (for production WebSocket channel layer)

### 1. Clone the Repository

```bash
git clone https://github.com/waqar1978/LearnEase-Server.git
cd LearnEase-Server
```

### 2. Create Virtual Environment

```bash
python -m venv venv
```

Activate the virtual environment:
- **Windows**: `venv\Scripts\activate`
- **macOS/Linux**: `source venv/bin/activate`

### 3. Install Dependencies

```bash
pip install -r requirements.txt
```

### 4. Configure Environment Variables

Create a `.env` file in the project root with the following variables:

```env
SECRET_KEY=your-secret-key
DEBUG=True
ALLOWED_HOSTS=localhost,127.0.0.1

DATABASE_NAME=learnease_db
DATABASE_USERNAME=your_db_user
DATABASE_PASSWORD=your_db_password
DATABASE_HOST=localhost
DATABASE_PORT=5432

CORS_WHITELIST=http://localhost:3000,http://localhost:5173

VERIFICATION_URL=http://localhost:8000/auth/verify
FRONTEND_URL=http://localhost:3000

EMAIL_HOST=smtp.gmail.com
EMAIL_PORT=587
EMAIL_HOST_USER=your-email@gmail.com
EMAIL_HOST_PASSWORD=your-app-password

MEDIA_URL=/media/
```

### 5. Setup Database

Create a PostgreSQL database:
```bash
createdb learnease_db
```

Apply migrations:
```bash
python manage.py migrate
```

### 6. Create Superuser (Optional)

```bash
python manage.py createsuperuser
```

### 7. Run the Server

Start the Daphne ASGI server:
```bash
daphne learn_ease_backend.asgi:application
```

The server will be accessible at `http://localhost:8000`

For development, you can also use:
```bash
python manage.py runserver
```

## API Documentation

The backend provides RESTful API endpoints for:
- `/auth/` - Authentication (login, register, verify, refresh token)
- `/users/` - User profile management
- `/classroom/` - Classroom operations
- `/messages/` - Message history
- `/documents/` - Document management
- `/whiteboard/` - Whiteboard operations
- `/activities/` - Teaching activities

WebSocket endpoints:
- `/ws/classroom/<room_id>/` - Classroom events
- `/ws/messages/<room_id>/` - Real-time chat
- `/ws/documents/<room_id>/` - Document updates
- `/ws/whiteboard/<room_id>/` - Whiteboard collaboration
- `/ws/activities/<room_id>/` - Live activities
- `/ws/video/<room_id>/` - Video call signaling

## Environment Variables

| Variable | Description | Example |
|----------|-------------|---------|
| `SECRET_KEY` | Django secret key for cryptographic signing | `django-insecure-xyz...` |
| `DEBUG` | Enable/disable debug mode | `True` or `False` |
| `ALLOWED_HOSTS` | Comma-separated list of allowed hosts | `localhost,example.com` |
| `DATABASE_NAME` | PostgreSQL database name | `learnease_db` |
| `DATABASE_USERNAME` | Database user | `postgres` |
| `DATABASE_PASSWORD` | Database password | `your_password` |
| `DATABASE_HOST` | Database host | `localhost` |
| `DATABASE_PORT` | Database port | `5432` |
| `CORS_WHITELIST` | Allowed CORS origins | `http://localhost:3000` |
| `VERIFICATION_URL` | Email verification URL | `http://localhost:8000/auth/verify` |
| `FRONTEND_URL` | Frontend application URL | `http://localhost:3000` |
| `EMAIL_HOST` | SMTP server host | `smtp.gmail.com` |
| `EMAIL_PORT` | SMTP server port | `587` |
| `EMAIL_HOST_USER` | Email account username | `your-email@gmail.com` |
| `EMAIL_HOST_PASSWORD` | Email account password | `your_app_password` |
| `MEDIA_URL` | Media files URL path | `/media/` |

## License

This project is open source and available for educational purposes.
