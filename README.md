# Grade Predict — Frontend

Frontend source code for **Web-Based System for Predicting Student Grades Using Data Science Techniques**

## Structure

```
grade_frontend/
├── templates/
│   ├── base.html               # Admin base layout (sidebar + topbar)
│   ├── login.html              # Login page (Admin + Student tabs)
│   ├── admin/
│   │   ├── dashboard.html      # Admin dashboard with charts
│   │   ├── students.html       # Student list with search/filter
│   │   ├── student_form.html   # Add/Edit student form
│   │   ├── student_view.html   # Student profile view
│   │   ├── faculty.html        # Faculty list
│   │   ├── faculty_form.html   # Add/Edit faculty form
│   │   ├── courses.html        # Course list
│   │   ├── course_form.html    # Add/Edit course form
│   │   ├── datasets.html       # Dataset upload & management
│   │   ├── dataset_preview.html# Dataset preview table
│   │   ├── ml.html             # ML model training & comparison
│   │   ├── predictions.html    # Grade predictions
│   │   ├── analytics.html      # Analytics with 4 charts
│   │   ├── notifications.html  # Notifications
│   │   ├── users.html          # User & role management
│   │   ├── user_form.html      # Add/Edit user form
│   │   └── settings.html       # System settings
│   └── student/
│       ├── base.html           # Student portal base layout
│       ├── dashboard.html      # Student dashboard with charts
│       ├── predict.html        # Grade prediction form + result
│       ├── predictions.html    # Prediction history
│       ├── courses.html        # My courses
│       └── profile.html        # Student profile
└── static/
    ├── css/
    │   ├── admin.css           # Admin panel styles + dark sidebar
    │   └── student.css         # Student portal styles
    └── js/
        └── admin.js            # Sidebar toggle, alerts, chart defaults
```

## Tech Used

- **HTML5** — Jinja2 templating
- **Bootstrap 5.3** — Responsive grid and components
- **Chart.js 4.4** — Bar, Doughnut, Line, Radar charts
- **Font Awesome 6.5** — Icons
- **Google Fonts (Inter)** — Typography
- **Custom CSS** — Professional blue-and-white design

## Backend Repo

https://github.com/Ajayshashtivel6/Grade-Predict
