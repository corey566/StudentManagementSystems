# SkillPro Institute - Technical Documentation & Report

## 1. Project Overview
SkillPro Institute is a reputed vocational training institute in Sri Lanka. This web application manages training programs, student registrations, course materials, and inquiries across branches in Colombo, Kandy, and Matara.

## 2. Plan and Design (LO1)

### 2.1 Similar System Comparison (Task 01-a)
The application was designed after analyzing platforms like Coursera and Udemy.
- **Design Factors:** Minimalist UI, clear call-to-action buttons, and categorized course listings.
- **Features:** Role-based access (Admin, Instructor, Student), search/filter capabilities, and interactive inquiry forms.

### 2.2 UI Design & Site Map (Task 01-b)
- **Site Map:**
  - Home -> Courses -> Enrollment
  - Student Portal -> Dashboard -> Timetables/Materials
  - Instructor Portal -> Content Management
  - Admin Panel -> User/Inquiry Management
- **Design Decisions:** Used a blue and white theme for professionalism. Mobile-responsive layout for accessibility.

## 3. Implementation (LO2 & LO3)

### 3.1 Frontend Functionalities (LO2)
- **Technologies:** HTML5, CSS3 (Flexbox/Grid), JavaScript (ES6+).
- **Features:** Responsive navigation, dynamic search filtering, client-side form validation.

### 3.2 Backend & Database (LO3)
- **Backend:** PHP 8.2 with PDO for secure database interactions.
- **Database Schema:**
  - `users`: Stores Admin, Instructor, and Student profiles.
  - `uploads`: Manages course materials and resources.
  - `inquiries`: Tracks visitor questions.
  - `registrations`: Handles course enrollments.
- **Security:** CSRF protection, password hashing (bcrypt), and SQL injection prevention via prepared statements.

## 4. Testing (LO4 - Task 03)

### 4.1 Testing Overview
Comprehensive testing was performed using manual and automated techniques to ensure stability and security.

### 4.2 Test Plan
| ID | Feature | Test Case | Expected Result | Status |
|----|---------|-----------|-----------------|--------|
| T01 | Auth | Login with valid admin credentials | Access to admin dashboard | Pass |
| T02 | Auth | Login with invalid password | "Invalid credentials" error message | Pass |
| T03 | Search | Filter IT materials by category | Only IT related documents shown | Pass |
| T04 | Upload | Upload 15MB file (limit 10MB) | Validation error displayed | Pass |
| T05 | Inquiry | Submit course inquiry form | Notification sent to admin | Pass |

### 4.3 Feedback Evaluation
Initial user testing indicated the need for a more intuitive dashboard. Navigation was simplified, and bulk actions were added for administrators based on feedback.

## 5. Conclusion
The SkillPro Institute web application fulfills all requirements specified in the CSE 5009 brief, providing a robust, secure, and user-friendly platform for vocational education management.
