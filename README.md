
# 🌸 SAKHI — Women Safety & Emergency Assistance System

> **SAKHI** is a full-stack women safety and emergency assistance platform designed to provide users with a quick and accessible way to manage emergency contacts and trigger SOS alerts during emergency situations.

---

## 📌 About the Project

SAKHI is a full-stack web application developed to address the need for a simple and accessible emergency assistance system.

The platform allows users to:

* Create and manage their account
* Securely log in to the application
* Add and manage emergency contacts
* Trigger an SOS alert
* Share emergency location information
* Store and view SOS alert history

The project demonstrates the integration of a modern React frontend with a Java Spring Boot backend and Oracle Database.

---

## 🎯 Problem Statement

During an emergency, contacting trusted people quickly can be difficult.

SAKHI aims to provide a centralized platform where users can maintain emergency contacts and trigger an SOS alert with minimal interaction.

The system is designed around the principle:

> **One tap → Emergency alert → Trusted contacts**

---

## ✨ Features

### 🔐 Authentication

* User registration
* User login
* User account management
* Authentication-based access

### 👥 Emergency Contacts

Users can manage their trusted emergency contacts.

* Add contacts
* View contacts
* Update contacts
* Delete contacts

### 🚨 SOS Emergency System

The SOS feature is the core functionality of SAKHI.

Users can trigger an emergency alert containing relevant emergency information.

The system records:

* User
* Emergency message
* Location coordinates
* Alert status
* Timestamp

### 📍 Location Support

The application can capture latitude and longitude information during an SOS event.

This information can be associated with the emergency alert for location-based assistance.

### 📜 SOS History

Users can view previously generated SOS alerts and their details.

### 🎨 Responsive UI

The frontend provides a clean and responsive interface designed for easy navigation and quick access to emergency functionality.

---

# 🏗️ System Architecture

```text
┌─────────────────────────────┐
│       ReactJS Frontend      │
│                             │
│ Pages • Components • Routes │
└──────────────┬──────────────┘
               │
               │ REST API
               ▼
┌─────────────────────────────┐
│       Spring Boot API       │
│                             │
│ Controllers                 │
│ Services                    │
│ DAO / JDBC                  │
└──────────────┬──────────────┘
               │
               │ SQL
               ▼
┌─────────────────────────────┐
│      Oracle Database 11g    │
│                             │
│ Users                       │
│ Emergency Contacts          │
│ SOS Alerts                  │
└─────────────────────────────┘
```

---

# 🛠️ Technology Stack

| Layer           | Technologies                      |
| --------------- | --------------------------------- |
| Frontend        | ReactJS, JavaScript, Tailwind CSS |
| Backend         | Java, Spring Boot                 |
| API             | REST API                          |
| Database        | Oracle Database 11g               |
| Database Tool   | Oracle SQL Developer              |
| Connectivity    | JDBC                              |
| Development     | VS Code, IntelliJ IDEA            |
| Version Control | Git, GitHub                       |

---

# 🗄️ Database Design

The application uses a relational database structure.

### USERS

Stores registered user information.

```text
USER
 ├── USER_ID
 ├── NAME
 ├── EMAIL
 ├── PHONE
 └── PASSWORD
```

### EMERGENCY_CONTACTS

Stores trusted contacts associated with users.

```text
EMERGENCY_CONTACT
 ├── CONTACT_ID
 ├── USER_ID
 ├── CONTACT_NAME
 ├── CONTACT_PHONE
 └── RELATION
```

### SOS_ALERTS

Stores emergency alert information.

```text
SOS_ALERT
 ├── SOS_ID
 ├── USER_ID
 ├── MESSAGE
 ├── LATITUDE
 ├── LONGITUDE
 ├── STATUS
 └── CREATED_AT
```

### Relationship

```text
             USERS
               │
        ┌──────┴──────┐
        │             │
        ▼             ▼
EMERGENCY_CONTACTS  SOS_ALERTS
        N             N
```

---

# 🔄 Core Application Flow

## Registration

```text
User
 ↓
Registration Form
 ↓
ReactJS
 ↓
REST API
 ↓
Spring Boot
 ↓
Oracle Database
 ↓
Registration Successful
```

## Login

```text
User
 ↓
Login Form
 ↓
ReactJS
 ↓
Authentication API
 ↓
Spring Boot
 ↓
Oracle Database
 ↓
Dashboard
```

## SOS

```text
User
 ↓
Press SOS
 ↓
Capture Location
 ↓
Enter/Generate Emergency Message
 ↓
SOS API
 ↓
Spring Boot
 ↓
Oracle Database
 ↓
SOS Alert Recorded
```

---

# 🔌 API Architecture

The frontend communicates with the backend through REST APIs.

Major API modules include:

```text
Authentication
│
├── Register
└── Login

Emergency Contacts
│
├── Create
├── Read
├── Update
└── Delete

SOS
│
├── Create Alert
└── View Alert History
```



---

# 🌟 Highlights

### 🚨 Emergency First Design

The application focuses on minimizing the number of interactions required during an emergency.

### 🔗 Full-Stack Integration

The project connects a ReactJS frontend with a Java Spring Boot backend and Oracle Database.

### 🗃️ Structured Database

Relational database design is used to maintain users, emergency contacts, and SOS records.

### 📍 Location-Based Alert Information

SOS records can include geographical coordinates to provide useful emergency location information.

---


# 👩‍💻 Project Information

**Project:** SAKHI
**Category:** Full-Stack Web Application
**Domain:** Women Safety & Emergency Assistance

### Technologies

**Frontend:** ReactJS + Tailwind CSS
**Backend:** Java + Spring Boot
**Database:** Oracle Database 11g
**API:** REST API
**Connectivity:** JDBC

---

## 📌 Note

This repository is maintained primarily as a **project showcase and portfolio reference**.

The source code is not intended to be provided as a ready-to-run application. The repository does not include deployment instructions, database credentials, or environment-specific configuration.

---

### ⭐ SAKHI

**A technology-driven approach toward safer and faster emergency assistance.**
