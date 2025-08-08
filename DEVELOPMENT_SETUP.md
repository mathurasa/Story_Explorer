# Startup Story Explorer - Development Setup Guide

## Prerequisites

### Required Software
- Python 3.10+
- Node.js 18+
- MySQL 8.0+
- Git
- Docker (optional)

### System Requirements
- 8GB RAM minimum
- 20GB free disk space
- Linux/macOS/Windows 10+

## Quick Start

### 1. Clone Repository
```bash
git clone <repository-url>
cd "Story Explorer"
```

### 2. Backend Setup

#### Create Virtual Environment
```bash
python3 -m venv venv
source venv/bin/activate  # Linux/macOS
# or
venv\Scripts\activate     # Windows
```

#### Install Dependencies
```bash
pip install -r requirements.txt
```

#### Environment Configuration
Create `.env` file in the root directory:
```env
# Django Settings
DEBUG=True
SECRET_KEY=your-secret-key-here
ALLOWED_HOSTS=localhost,127.0.0.1

# Database
DB_ENGINE=django.db.backends.mysql
DB_NAME=story_explorer_dev
DB_USER=story_explorer_user
DB_PASSWORD=your_password
DB_HOST=localhost
DB_PORT=3306

# Email (for development)
EMAIL_BACKEND=django.core.mail.backends.console.EmailBackend

# JWT Settings
JWT_SECRET_KEY=your-jwt-secret
JWT_ACCESS_TOKEN_LIFETIME=60
JWT_REFRESH_TOKEN_LIFETIME=1440

# File Storage
MEDIA_URL=/media/
MEDIA_ROOT=media/
STATIC_URL=/static/
STATIC_ROOT=staticfiles/

# Redis (for caching)
REDIS_URL=redis://localhost:6379/0

# AWS S3 (optional, for production)
AWS_ACCESS_KEY_ID=
AWS_SECRET_ACCESS_KEY=
AWS_STORAGE_BUCKET_NAME=
AWS_S3_REGION_NAME=
```

#### Database Setup
```bash
# Create MySQL database
mysql -u root -p
CREATE DATABASE story_explorer_dev CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
CREATE USER 'story_explorer_user'@'localhost' IDENTIFIED BY 'your_password';
GRANT ALL PRIVILEGES ON story_explorer_dev.* TO 'story_explorer_user'@'localhost';
FLUSH PRIVILEGES;
EXIT;

# Run migrations
python manage.py migrate

# Create superuser
python manage.py createsuperuser
```

#### Run Development Server
```bash
python manage.py runserver
```

### 3. Frontend Setup

#### Install Dependencies
```bash
cd frontend
npm install
```

#### Environment Configuration
Create `.env.local` file in the frontend directory:
```env
NEXT_PUBLIC_API_URL=http://localhost:8000/api/v1
NEXT_PUBLIC_APP_URL=http://localhost:3000
```

#### Run Development Server
```bash
npm run dev
```

### 4. Mobile App Setup (Optional)

#### Install Dependencies
```bash
cd mobile
npm install
```

#### iOS Setup (macOS only)
```bash
cd ios
pod install
cd ..
npx react-native run-ios
```

#### Android Setup
```bash
npx react-native run-android
```

## Development Workflow

### 1. Git Workflow
```bash
# Create feature branch
git checkout -b feature/TASK-001-user-authentication

# Make changes and commit
git add .
git commit -m "feat: implement user authentication"

# Push to remote
git push origin feature/TASK-001-user-authentication

# Create pull request
# Merge after review
```

### 2. Code Quality

#### Python (Backend)
```bash
# Install development dependencies
pip install -r requirements-dev.txt

# Run linting
flake8 story_explorer/ stories/
black story_explorer/ stories/
isort story_explorer/ stories/

# Run tests
python manage.py test

# Run coverage
coverage run --source='.' manage.py test
coverage report
```

#### JavaScript (Frontend)
```bash
# Run linting
npm run lint

# Run tests
npm run test

# Run type checking
npm run type-check
```

### 3. Database Management

#### Create Migration
```bash
python manage.py makemigrations stories
```

#### Apply Migrations
```bash
python manage.py migrate
```

#### Reset Database
```bash
python manage.py flush
python manage.py loaddata initial_data.json
```

### 4. API Testing

#### Using Django REST Framework
```bash
# Start server
python manage.py runserver

# Visit API root
http://localhost:8000/api/v1/
```

#### Using Postman
1. Import the Postman collection from `docs/postman/`
2. Set up environment variables
3. Test endpoints

### 5. Performance Testing

#### Load Testing
```bash
# Install locust
pip install locust

# Run load test
locust -f load_tests/locustfile.py
```

#### Database Performance
```bash
# Analyze slow queries
python manage.py dbshell
SHOW PROCESSLIST;
```

## Troubleshooting

### Common Issues

#### 1. Database Connection Error
```bash
# Check MySQL service
sudo systemctl status mysql

# Restart MySQL
sudo systemctl restart mysql

# Check connection
mysql -u story_explorer_user -p story_explorer_dev
```

#### 2. Port Already in Use
```bash
# Find process using port
lsof -i :8000

# Kill process
kill -9 <PID>
```

#### 3. Virtual Environment Issues
```bash
# Recreate virtual environment
rm -rf venv
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt
```

#### 4. Node Modules Issues
```bash
# Clear cache and reinstall
rm -rf node_modules package-lock.json
npm cache clean --force
npm install
```

### Getting Help

1. Check the documentation in `docs/`
2. Search existing issues on GitHub
3. Create a new issue with detailed information
4. Contact the development team

## Deployment

### Staging Environment
```bash
# Deploy to staging
git push origin staging
# Automated deployment via CI/CD
```

### Production Environment
```bash
# Deploy to production
git push origin main
# Automated deployment via CI/CD
```

## Contributing

1. Read the contributing guidelines
2. Follow the coding standards
3. Write tests for new features
4. Update documentation
5. Submit pull request

## License

This project is licensed under the MIT License.
