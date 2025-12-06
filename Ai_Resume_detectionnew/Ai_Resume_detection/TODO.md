# TODO: Enable HTTPS for Django Development Server

- [x] Add django-sslserver to requirements.txt
- [x] Update backend/settings.py: Add '127.0.0.1' and 'localhost' to ALLOWED_HOSTS, and add HTTPS versions to CSRF_TRUSTED_ORIGINS
- [x] Update docker-compose.yml: Change command to use runsslserver
- [x] Run docker-compose up to start the server with HTTPS
