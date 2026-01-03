# Educational Portal - Replit Configuration

## Overview

Educational Portal is a comprehensive educational resource management system designed for universities and academic institutions. The platform enables multi-department course material management with features including user authentication, file uploads with approval workflows, download tracking, rating systems, and administrative controls. The system supports three departments: IT, Business Management, and Biomedical.

## User Preferences

Preferred communication style: Simple, everyday language.

## System Architecture

### Backend Architecture
- **Language**: PHP 8.2+ with PDO for database interactions
- **Pattern**: Traditional MVC-like structure with separate concerns for authentication, file handling, and admin operations
- **Security Implementation**: CSRF protection, bcrypt password hashing, prepared statements for SQL injection prevention, input sanitization, and XSS protection

### Frontend Architecture
- **Technologies**: HTML5, CSS3 (Flexbox/Grid), JavaScript ES6+
- **Framework**: Bootstrap for responsive UI components
- **Design**: Mobile-responsive with blue/white professional theme
- **Features**: Client-side form validation, dynamic search filtering, Bootstrap tooltips

### Data Storage
- **Primary Database**: SQLite (default) - file-based at `database/education_portal.db`
- **Alternative Database**: PostgreSQL support available via `USE_POSTGRESQL=true` environment variable
- **File Storage**: Local filesystem with `uploads/` directory for educational materials

### Database Schema
- `users` - User accounts with role-based access (Admin, Instructor, Student)
- `departments` - Academic departments (IT, Business Management, Biomedical)
- `modules` - Course modules organized by department
- `categories` - Material categories for organization
- `uploads` - Educational materials with approval workflow status
- `comments` - User feedback and ratings
- `downloads` - Download tracking for analytics

### Authentication & Authorization
- Role-based access control with three user types: Admin, Instructor, Student
- Session-based authentication
- Default admin credentials: admin / admin123

## External Dependencies

### PHP Extensions
- SQLite extension (included with PHP by default)
- PDO for database abstraction

### Frontend Libraries
- Bootstrap (CSS framework for responsive design)

### Database Options
- SQLite (default, no external service required)
- PostgreSQL (optional, requires external database service)

### Server Requirements
- PHP 8.2+ with built-in server or Apache/Nginx
- 100MB+ free disk space for file uploads
- Writable `uploads/` directory with 755 permissions