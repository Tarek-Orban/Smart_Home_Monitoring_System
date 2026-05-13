# Smart Home Monitoring System

A modern full-stack smart home web application designed to monitor and manage home resources, appliances, automation workflows, and energy consumption in real time.

The system provides interactive dashboards, analytics, automation management, reports, goals tracking, and multi-user support to simulate a complete smart home ecosystem.

---

# Authors

Developed by:

* Tarek Mohamed
* Omar Mahmoud
* Omar Shaltout
* Abdulrahman Ragab
---

# Features

## Core Features

* Smart Home Dashboard
* Real-Time Appliance Monitoring
* Appliance Control System
* Automation & Scheduling
* Energy Consumption Tracking
* Goals & Usage Optimization
* Reports & Analytics
* User Authentication & Session Management
* Settings & Preferences Management
* Responsive User Interface

---

# Technologies Used

## Backend

* PHP
* MySQL
* REST-style APIs
* Session Authentication

## Frontend

* HTML5
* CSS3
* JavaScript

## Database

* MySQL (`smarthome.sql`)

---

# Project Structure

```bash
AOT/
│
├── api/                          # Backend API endpoints
├── config/                       # Configuration files
├── data/                         # Local JSON data
├── models/                       # Application models
├── views/                        # Frontend pages
│
├── dashboard.php
├── appliances.php
├── automation.php
├── goals.php
├── reports.php
├── settings.php
├── login.php
│
└── smarthome.sql
```

---

# Installation & Setup

## 1. Clone the Repository

```bash
git clone https://github.com/Tarek-Orban/Smart_Home_Monitoring_System.git
```

---

## 2. Move Project to XAMPP `htdocs`

Move the project folder to:

```bash
C:/xampp/htdocs/
```

Example:

```bash
C:/xampp/htdocs/AOT
```

---

## 3. Create Database

Open **phpMyAdmin** and create a database named:

```sql
smarthome
```

---

## 4. Import Database File

Import:

```bash
smarthome.sql
```

into the `smarthome` database.

---

## 5. Configure Database Connection

Open:

```bash
config/config.php
```

Update your database credentials:

```php
$host = "localhost";
$user = "root";
$password = "";
$database = "smarthome";
```

---

## 6. Run the Project

Start the following services in XAMPP:

* Apache
* MySQL

Then open:

```bash
http://localhost/AOT/
```

---

# Main Modules

## Dashboard

Provides real-time monitoring and overview statistics for smart home devices and resources.

---

## Appliances

Manage, monitor, and control connected appliances.

---

## Automation

Create smart automation workflows and scheduled actions.

---

## Goals

Track energy-saving goals and monitor resource optimization.

---

## Reports

Generate analytics and detailed reports for system usage.

---

## Settings

Manage user accounts, preferences, and system settings.

---

# API Endpoints

Example API routes:

```bash
/api/dashboard.php
/api/appliances.php
/api/automation.php
/api/goals.php
/api/reports.php
/api/settings.php
```

---

# Screenshots

## Login Page

![Login](Documentation%20and%20Diagrams/login.png)

---

## Owner Dashboard

![Owner Dashboard](Documentation%20and%20Diagrams/Dashboard%20owner.jpeg)

---

## Tenant Dashboard

![Tenant Dashboard](Documentation%20and%20Diagrams/Dashboard%20tenant.png)

---

## Guest Dashboard

![Guest Dashboard](Documentation%20and%20Diagrams/dashboard%20guest.png)

---

## Application Overview

![Application](Documentation%20and%20Diagrams/app.jpeg)

---

## Automation System

![Automation](Documentation%20and%20Diagrams/auto.jpeg)

---

## Goals Management

![Goals](Documentation%20and%20Diagrams/goals.jpeg)

![Goals 2](Documentation%20and%20Diagrams/goals2.jpeg)

---

## Reports & Analytics

![Reports](Documentation%20and%20Diagrams/reports.jpeg)

---

## Settings

![Settings](Documentation%20and%20Diagrams/settings.png)

![Settings 2](Documentation%20and%20Diagrams/settings2.png)

---

# Functional Highlights

* Clean and organized architecture
* REST-style backend APIs
* Session-based authentication
* Modular structure for scalability
* Easy database integration
* Simple deployment using XAMPP
* Smart home simulation environment

---

# Future Improvements

* Real IoT Device Integration
* AI-Based Automation Suggestions
* Push Notifications
* Live Device Synchronization
* Advanced Data Visualization
* Mobile Responsive Enhancements
* Role-Based Access Control
* MQTT Integration
* Cloud Deployment Support

---

# License

This project was developed for educational and academic purposes.

---

# Repository

[https://github.com/Tarek-Orban/Smart_Home_Monitoring_System](https://github.com/Tarek-Orban/Smart_Home_Monitoring_System)
