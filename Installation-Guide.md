# The Hive - Installation Guide

This document provides the steps required to download and run **The Hive** application from its Git repository.

---

## Requirements

* **Docker**: Version 20.10 or higher
* **Docker Compose**: Version 2.0 or higher
* **Git**: To clone the repository

---

## Installation Steps

### 1. Clone the Repository

```bash
git clone <repository-url>
cd SWE573_term_project
```

---

### 2. Create an Environment Variables File

Create a `.env` file in the project root directory and add the following variables:

```bash
# Database Settings
POSTGRES_DB=the_hive_db
POSTGRES_USER=the_hive_user
POSTGRES_PASSWORD=your_secure_password_here

# Django Settings
SECRET_KEY=your-secret-key-here-change-this-in-production
DEBUG=True
ALLOWED_HOSTS=localhost,127.0.0.1,backend

# Database Host (automatically configured in Docker Compose)
DB_HOST=db
```

**Important:** In a production environment, make sure to generate strong and secure values for `SECRET_KEY` and `POSTGRES_PASSWORD`.

---

### 3. Start the Docker Containers

```bash
docker-compose up -d
```

This command will:

* Start the PostgreSQL database container
* Build and start the Django backend container
* Build and start the React frontend container
* Run all services in the background

---

### 4. Run Database Migrations

Migrations run automatically, but you can also run them manually:

```bash
docker-compose exec backend python manage.py migrate
```

---

### 5. (Optional) Create a Django Admin Superuser

To access the Django admin panel, create a superuser:

```bash
docker-compose exec backend python manage.py createsuperuser
```

Or directly through the shell:

```bash
docker-compose exec backend python manage.py shell -c "from django.contrib.auth.models import User; user = User.objects.create_user('admin', 'admin@example.com', 'your_password'); user.is_superuser = True; user.is_staff = True; user.save()"
```

---

### 6. Access the Application

* **Frontend (Main App)**: [http://localhost:3000/](http://localhost:3000)
* **Django Admin**: [http://localhost:3000/admin/](http://localhost:3000/admin/)

---

## Useful Commands

### Stop Containers

```bash
docker-compose down
```

### Stop Containers and Remove Volumes (Deletes Database Data)

```bash
docker-compose down -v
```

### View Logs

```bash
# Logs from all services
docker-compose logs

# Only backend logs
docker-compose logs backend

# Only frontend logs
docker-compose logs frontend

# Live log stream
docker-compose logs -f backend
```

### Access Containers

```bash
# Enter the backend container
docker-compose exec backend sh

# Enter the database container
docker-compose exec db psql -U the_hive_user -d the_hive_db
```

### Rebuild the Frontend

```bash
docker-compose build frontend
docker-compose up -d frontend
```

### Rebuild the Backend

```bash
docker-compose build backend
docker-compose up -d backend
```

---

## Troubleshooting

### Port 3000 Is Already in Use

If port 3000 is already in use, change the frontend port in `docker-compose.yml`:

```yaml
ports:
  - "3001:80"  # Use 3001 instead of 3000
```

### Database Connection Error

1. Check if the database container is running:

   ```bash
   docker-compose ps db
   ```

2. Verify your database information in the `.env` file.

3. Restart the containers:

   ```bash
   docker-compose restart
   ```

### Migration Errors

If you encounter migration errors:

```bash
docker-compose exec backend python manage.py migrate --run-syncdb
```

### Frontend Changes Not Appearing

To apply frontend changes:

```bash
docker-compose build frontend
docker-compose up -d frontend
```

Then perform a hard refresh in your browser (Ctrl+Shift+R or Cmd+Shift+R).

---

## Development Notes

* Backend code is located in the `./backend` directory, frontend code in the `./frontend` directory.
* Backend and frontend are mounted as volumes, so code changes are reflected immediately.
* For production builds, the frontend must be built.
* Database data is stored in a Docker volume (`postgres_data`).

---

## Production Deployment

For production environments:

1. Set `DEBUG=False`
2. Generate a strong `SECRET_KEY`
3. Update `ALLOWED_HOSTS` with your domain name
4. Add SSL certificates (may require Nginx configuration)
5. Consider using a separate `docker-compose.prod.yml` file for production setup