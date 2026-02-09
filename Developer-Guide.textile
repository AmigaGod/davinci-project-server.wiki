This page explains how to work on the codebase.

Project Structure
- Backend: Flask application
- Frontend: HTML, CSS, JavaScript
- Database: PostgreSQL 15
- Deployment: Docker Compose

Backend Development
The backend provides:
- Project listing
- Lock/unlock endpoints
- Delete functionality
- Metadata queries
To modify backend logic, edit the Flask application file (app.py or server.py).

Frontend Development
The frontend is a static web interface.
It communicates with the backend using JSON endpoints.
Key files:
- index.html
- app.js
- styles.css

Database Access
The backend connects directly to PostgreSQL using psycopg2.

Running Without Docker
You can run the backend manually:
python app.py
But PostgreSQL must be running separately.
