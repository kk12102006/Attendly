# Attendly — Student Attendance & Task Manager

Attendly is a Flask web application that helps students manage their subjects, weekly class timetable, attendance, academic tasks, and progress reports in one place. Attendance and task reminders can also be sent by email at times chosen by each student.

The application uses individual student accounts and a local SQLite database. It is designed to run locally or be deployed with a production WSGI server and a separately managed notification scheduler.

## Features

### Student accounts and dashboard

- Register and sign in with a university seat number (USN) or email address.
- View a private dashboard with student details, attendance summary, subjects, remaining tasks, and notification settings.
- Passwords are stored as hashes; forms are protected with CSRF tokens.

### Subjects and timetable

- Create, edit, and remove subjects.
- Set the scheduled class count and minimum attendance percentage for each subject.
- Build a weekly timetable with manual class entry or PDF import.
- Edit and remove timetable slots, or replace the saved timetable.
- Timetable entries are checked for invalid times and overlapping classes.
- PDF entries are shown in a review screen before saving, where days, times, periods, and subject mappings can be corrected.
- Timetable PDF uploads are limited to 5 MB.

### Attendance tracking

- Mark attendance for a scheduled class on today’s or a past date as **Present**, **Absent**, or **No class**.
- Review attendance history and correct previously saved records.
- View attendance summaries and absence limits for each subject.
- Future attendance dates are not accepted, and Present/Absent records cannot exceed the subject’s configured scheduled class count.

**How attendance is calculated:** Present and Absent records count as completed classes. No class records are displayed separately and excluded from the attendance percentage. A subject’s percentage is `Present / (Present + Absent) × 100`. The maximum permitted absences are `floor(scheduled classes × (100 − minimum attendance %) / 100)`. The overview and reports warn when no permitted absences remain and show a shortage warning when the limit is exceeded.

### Tasks and reminders

- Create academic or personal tasks with a title, deadline, optional description, and optional subject.
- Edit, delete, complete, and reopen tasks.
- View tasks grouped as overdue, pending, or completed.
- See pending tasks on the dashboard beginning seven days before their deadline; overdue tasks remain visible until completed.
- Opt in to daily task reminder emails.

### Reports and analytics

- Review overall and subject-level attendance summaries, alerts, and charts.
- Explore monthly attendance reports and date-wise attendance records.
- Filter reports by subject, date range, month, year, and attendance status where applicable.
- Download overall or subject-level reports as PDF or Excel workbooks.

### Email notifications

- Enable attendance and task notifications independently and choose a separate daily time for each.
- Attendance reminders identify subjects scheduled for that day with two or fewer permitted absences remaining.
- Task reminders combine pending tasks due within the next seven days, including overdue tasks.
- The scheduler checks for due notifications once per minute in the configured timezone. Notification preferences are disabled by default.
- Email is optional; the application can be used without SMTP configuration.

## Technology

- **Backend:** Python, Flask, Werkzeug, Flask-WTF
- **Database:** SQLite
- **Reports:** Matplotlib, ReportLab, openpyxl
- **Timetable PDF processing:** PyMuPDF and Pillow; Tesseract OCR for scanned PDFs
- **Notifications:** APScheduler, SMTP with TLS, filelock
- **Frontend:** Jinja templates, Bootstrap 5.3, custom CSS and JavaScript

Bootstrap is loaded from a CDN, so the browser needs internet access to load the framework styles and scripts.

## Requirements

- Python 3.10 or newer
- Packages in `requirements.txt`
- Tesseract OCR only if you need to import scanned or image-based timetable PDFs

Text-based timetable PDFs do not require Tesseract. Scanned PDFs are processed locally with Tesseract; uploaded document images are not sent to an external OCR service. PDF extraction is an estimate, so review and correct the preview before saving.

## Run locally

Run these commands from the `StudentAttendanceManager` project directory.

### Windows PowerShell

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
python app.py
```

### macOS or Linux

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
python app.py
```

Open [http://127.0.0.1:5000](http://127.0.0.1:5000) and create an account. The application initializes its tables in `attendance.db` on startup. The built-in Flask server is for local development; use a production WSGI server when deploying.

## Configuration

The app loads an optional `.env` file from the project directory. Create one if you want to configure a stable session key, email notifications, or OCR. For example:

```dotenv
SECRET_KEY=replace_with_a_long_random_value

# Optional: enable email notifications
SMTP_EMAIL=your-sender@gmail.com
SMTP_APP_PASSWORD=your-google-app-password
SMTP_HOST=smtp.gmail.com
SMTP_PORT=587
NOTIFICATION_TIMEZONE=Asia/Kolkata

# Optional: scanned timetable PDFs
TESSERACT_LANG=eng
# TESSERACT_CMD=C:\Program Files\Tesseract-OCR\tesseract.exe
```

| Variable | Purpose | Default |
| --- | --- | --- |
| `SECRET_KEY` | Signs Flask session cookies. Set a stable, private value for deployments. | Random value generated at app startup |
| `SMTP_EMAIL` | Sender email address for notifications. | Empty (email not configured) |
| `SMTP_APP_PASSWORD` | SMTP account password or provider app password. | Empty |
| `SMTP_HOST` | SMTP server hostname. | `smtp.gmail.com` |
| `SMTP_PORT` | SMTP server port; delivery uses STARTTLS. | `587` |
| `NOTIFICATION_TIMEZONE` | Timezone used for notification schedules. | `Asia/Kolkata` |
| `TESSERACT_CMD` | Tesseract executable path, if it is not available on `PATH`. | `tesseract` from `PATH` |
| `TESSERACT_LANG` | Installed Tesseract language code for OCR. | `eng` |

Keep `.env` private and never commit credentials. For Gmail, use a Google App Password rather than your account sign-in password; Google requires 2-Step Verification to create one. If `SECRET_KEY` is not set, a new value is generated at startup and existing browser sessions will no longer be valid after a restart.

### Configure Tesseract on Windows

Install Tesseract OCR and make sure its executable is available on `PATH`, or set `TESSERACT_CMD` in `.env`, for example:

```dotenv
TESSERACT_CMD=C:\Program Files\Tesseract-OCR\tesseract.exe
```

Restart the terminal after changing `PATH`. Set `TESSERACT_LANG` to a language code installed with Tesseract when English is not appropriate.

## Run the notification scheduler

Running `python app.py` starts the web application and its single-instance background scheduler for local use. For a production deployment, run one persistent scheduler process alongside the web workers:

```bash
python notification_scheduler.py
```

Keep this process running under a service manager or process supervisor. The scheduler uses a database-specific lock so multiple web workers do not run duplicate schedulers. Platforms that suspend background processes need a separate always-on worker or scheduled-job service.

Notification delivery failures are logged in the database and are not retried again on the same calendar day. When SMTP is not configured or delivery fails, the web application remains available, but the email will not be sent.

## Run tests

The project uses Python’s built-in `unittest` runner:

```bash
python -m unittest discover -s tests -v
```

Run only the notification tests with:

```bash
python -m unittest discover -s tests -p "test_notifications.py" -v
```

Notification tests mock SMTP and do not send real email.

## Project structure

```text
StudentAttendanceManager/
├── app.py                         # Flask app factory and local entry point
├── config.py                      # Application and environment configuration
├── notification_scheduler.py      # Standalone scheduler process
├── database/
│   └── db_connection.py           # SQLite connection and schema initialization
├── routes/                        # Authentication and application routes
├── services/                      # Attendance, tasks, reports, PDF and email logic
├── templates/                     # Jinja pages
├── static/                        # CSS and JavaScript
├── tests/                          # unittest test suite
├── uploads/timetables/            # Uploaded timetable PDFs
├── requirements.txt
└── attendance.db                  # Local SQLite database
```

## Data and deployment notes

- Student records, timetable entries, attendance, tasks, and notification logs are stored in SQLite. Back up `attendance.db` before moving or replacing the database.
- Uploaded timetable PDFs are stored under `uploads/timetables/`.
- Use a stable `SECRET_KEY`, HTTPS, and production-appropriate cookie settings when deploying. Do not expose the Flask development server directly to the internet.
- Configure and supervise exactly one notification scheduler for the application database.
