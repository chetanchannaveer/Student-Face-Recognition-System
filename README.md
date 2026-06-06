# Student Attendance System (Official Guide)

A full-stack application for managing student attendance using face recognition, with Admin and Student portals.

## Features

- **Admin Portal**
  - Add student details (USN, Name, Student/Parent Phone, Email)
  - Upload student photos and build face encodings
  - Create/Stop sessions and run live attendance (webcam)
  - Mark remaining students Absent and send SMS (Twilio)
  - View attendance records per session

- **Student Portal**
  - Login using USN + password (JWT)
  - If password not created: request OTP over email and set password
  - View attendance history grouped per session

- **Face Recognition**
  - Live capture with OpenCV
  - DeepFace embeddings and cosine matching
  - 5-minute attendance window from session start

## Tech Stack

- Backend: Django, Django REST Framework, SimpleJWT
- Frontend: React + Vite + React Router + Bootstrap
- Database: SQLite (default). You can switch to Postgres via `DATABASE_URL`.
- Face Recognition: OpenCV + DeepFace
- SMS: Twilio (optional; mocked if not configured)

## Project Structure

- `backend/` Django project (apps: `accounts/`, `attendance/`, `face_recognition_app/`)
- `frontend/` React app (Vite)
- `media/student_photos/<USN>/` stored photos for encodings

## Setup

1) Python dependencies

```bash
pip install -r requirements.txt
```

2) Environment variables (`.env` at repo root)

```
SECRET_KEY=dev-secret
DEBUG=True
# Optional DB override (defaults to SQLite)
# DATABASE_URL=postgres://user:pass@localhost:5432/attendance

# Twilio (optional; if omitted, SMS is mocked to console)
TWILIO_ACCOUNT_SID=
TWILIO_AUTH_TOKEN=
TWILIO_PHONE_NUMBER=

# Email (optional; if omitted, emails are mocked to console)
EMAIL_HOST=smtp.gmail.com
EMAIL_PORT=587
EMAIL_HOST_USER=your_email@gmail.com
EMAIL_HOST_PASSWORD=your_app_password
EMAIL_USE_TLS=True
DEFAULT_FROM_EMAIL=Attendance System <your_email@gmail.com>
```

3) Migrations

The project introduces `PasswordOTP` for student email OTP verification. Run:

```bash
cd backend
python manage.py makemigrations
python manage.py migrate
```

4) Run servers

Backend (default 8000):

```bash
python manage.py runserver 0.0.0.0:8000
```

Frontend (Vite):

```bash
cd ../frontend
npm install
npm run dev
```

Ensure the frontend is configured to proxy API calls to the backend (e.g., vite proxy or same-origin if served via Django).

## Key Flows

- **Admin First Run**
  - Home page checks `/api/accounts/admin/exists/`.
  - If no admin exists, create one via `/api/accounts/admin/setup/`.
  - Then login at `/admin` (JWT via `/api/accounts/token/`).

- **Admin Dashboard**
  - Add students: `POST /api/accounts/students/`
  - Upload photo: `POST /api/accounts/student/upload-photo/`
  - Build encodings: `POST /api/face/build_encodings/`
  - Start session: `POST /api/attendance/sessions/start/`
  - Stop session: `POST /api/attendance/sessions/{id}/stop/`
  - Start live: `POST /api/face/start/`
  - Stop live: `POST /api/face/stop/`
  - Mark remaining Absent + SMS: `POST /api/attendance/sessions/{id}/mark_absent/`

- **Student Login**
  - USN login: `POST /api/accounts/student/login-usn/` → { access, refresh }
  - Request OTP: `POST /api/accounts/student/request-otp/` → email 6-digit code
  - Verify OTP & set password: `POST /api/accounts/student/verify-otp/`
  - Attendance history: `GET /api/accounts/student/attendance-history/`

## Attendance Window

- Present is only recorded within 5 minutes from `session.start_time`.
- Enforced in:
  - Manual present API: `POST /api/attendance/records/mark_present/`
  - Live recognition: `face_recognition_app/views.py` during `_recognize_and_mark`, `start`, and `capture`.

## Notes

- If Twilio or Email credentials are not set, the app will mock those actions and log to console.
- After uploading student photos, always click “Build Encodings” before starting live attendance.

## Development Tips

- Frontend JWT persistence: `frontend/src/api/client.js` stores access token in `localStorage`.
- Photos are stored under `media/student_photos/<USN>/`.
- To switch to Postgres, set `DATABASE_URL` in `.env` and configure Django to read it (e.g., via `dj-database-url`).

## License

MIT
# Student Attendance System

A comprehensive full-stack web application for managing student attendance using face recognition technology.

## Features

### Admin Portal
- Admin authentication with email verification
- Student management (Add/Update student details)
- Photo database management for face recognition
- Live attendance system with camera integration
- SMS alerts for absent students
- Attendance reports and analytics

### Student Portal
- Student login with USN and password
- Password setup via email verification
- View attendance history
- View notifications from admin

### Face Recognition System
- Real-time face detection and recognition
- Automatic attendance marking
- 5-minute timeout for absent marking
- Photo comparison using OpenCV and face_recognition

## Tech Stack

- **Backend**: Django REST Framework
- **Frontend**: React.js
- **Database**: PostgreSQL
- **Face Recognition**: OpenCV + face_recognition library
- **SMS Integration**: Twilio API
- **Authentication**: JWT tokens

## Installation

1. Clone the repository
2. Install Python dependencies:
   ```bash
   pip install -r requirements.txt
   ```

3. Set up PostgreSQL database
4. Configure environment variables in `.env` file
5. Run migrations:
   ```bash
   python manage.py migrate
   ```

6. Start the development server:
   ```bash
   python manage.py runserver
   ```

## Environment Variables

Create a `.env` file in the root directory with:

```
SECRET_KEY=your_django_secret_key
DEBUG=True
DATABASE_URL=postgresql://username:password@localhost:5432/attendance_db
TWILIO_ACCOUNT_SID=your_twilio_sid
TWILIO_AUTH_TOKEN=your_twilio_token
TWILIO_PHONE_NUMBER=your_twilio_phone
EMAIL_HOST_USER=your_email@gmail.com
EMAIL_HOST_PASSWORD=your_email_password
```

## Usage

1. Start the application
2. If no students exist, admin login will be available
3. Create admin credentials via email if not exists
4. Add student details and photos
5. Start live attendance sessions
6. Students can login to view their attendance

## API Endpoints

- `/api/admin/login/` - Admin authentication
- `/api/admin/students/` - Student management
- `/api/attendance/start/` - Start attendance session
- `/api/attendance/capture/` - Capture and process attendance
- `/api/student/login/` - Student authentication
- `/api/student/attendance/` - View attendance history

## Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Submit a pull request
"# smart-attendance" 
"# smart-attendance" 
