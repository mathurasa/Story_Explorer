# Story Explorer

A Django web application for exploring and managing stories.

## Prerequisites

- Python 3.10+
- MySQL Server
- pip (Python package installer)

## Setup Instructions

### 1. Clone the Repository
```bash
git clone <repository-url>
cd "Story Explorer"
```

### 2. Create and Activate Virtual Environment
```bash
python3 -m venv venv
source venv/bin/activate  # On Linux/Mac
# or
venv\Scripts\activate  # On Windows
```

### 3. Install Dependencies
```bash
pip install -r requirements.txt
```

### 4. MySQL Database Setup

#### Install MySQL (if not already installed)
```bash
sudo apt update
sudo apt install mysql-server
```

#### Start MySQL Service
```bash
sudo systemctl start mysql
sudo systemctl enable mysql
```

#### Secure MySQL Installation
```bash
sudo mysql_secure_installation
```

#### Create Database
```bash
sudo mysql -u root -p
```

In the MySQL prompt:
```sql
CREATE DATABASE story_explorer_db CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
CREATE USER 'story_explorer_user'@'localhost' IDENTIFIED BY 'your_password';
GRANT ALL PRIVILEGES ON story_explorer_db.* TO 'story_explorer_user'@'localhost';
FLUSH PRIVILEGES;
EXIT;
```

#### Update Database Settings (Optional)
If you created a custom user, update the database settings in `story_explorer/settings.py`:
```python
DATABASES = {
    'default': {
        'ENGINE': 'django.db.backends.mysql',
        'NAME': 'story_explorer_db',
        'USER': 'story_explorer_user',
        'PASSWORD': 'your_password',
        'HOST': 'localhost',
        'PORT': '3306',
        'OPTIONS': {
            'charset': 'utf8mb4',
        },
    }
}
```

### 5. Run Django Migrations
```bash
python manage.py migrate
```

### 6. Create Superuser (Optional)
```bash
python manage.py createsuperuser
```

### 7. Run the Development Server
```bash
python manage.py runserver
```

The application will be available at `http://127.0.0.1:8000/`

## Project Structure

```
Story Explorer/
├── manage.py                 # Django management script
├── requirements.txt          # Python dependencies
├── README.md                # This file
├── venv/                    # Virtual environment
└── story_explorer/          # Django project settings
    ├── __init__.py
    ├── settings.py          # Project settings
    ├── urls.py              # URL configuration
    ├── wsgi.py              # WSGI configuration
    └── asgi.py              # ASGI configuration
```

## Development

### Activating the Virtual Environment
Always activate the virtual environment before working on the project:
```bash
source venv/bin/activate
```

### Installing New Dependencies
```bash
pip install package_name
pip freeze > requirements.txt
```

### Running Tests
```bash
python manage.py test
```

## Technologies Used

- **Backend**: Django 5.2.5
- **Database**: MySQL 8.0
- **Python**: 3.10+
- **Package Management**: pip

## Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Run tests
5. Submit a pull request

## License

This project is licensed under the MIT License.
