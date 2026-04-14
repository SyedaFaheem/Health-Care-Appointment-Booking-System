

# 🏥 Health Care Appointment Booking System

## 📌 Overview

The Health Care App is a **web-based appointment booking system** that allows patients to search for doctors, register, and book appointments based on specialization. The system supports multiple roles including Admin, Doctor, Patient, and Staff, ensuring efficient management of healthcare operations.

---

## 🎯 Key Features

### 👤 Patient

* Register and manage profile
* Search doctors by specialization
* Book appointments
* Cancel appointments
* Download invoice

---

### 👨‍⚕️ Doctor

* View assigned patients
* Manage appointments
* Update patient reports

---

### 🛠️ Admin

* Create and manage doctors
* Define specializations
* Create and manage appointment slots
* Monitor system activity

---

### 👥 Staff

* Assist in appointment and slot management

---

## 🧱 System Architecture

This project follows a **Spring Boot MVC architecture** with layered design:

* **Controller Layer** → Handles HTTP requests
* **Service Layer** → Business logic
* **Repository Layer** → Database operations
* **Entity Layer** → Data models
* **View Layer** → Thymeleaf templates

---

## 📂 Project Structure

```id="p0s3fk"
src/main/java/com/cuny/queenscollege
├── config/              # App and Security configuration
├── constants/           # Enums (UserRoles, SlotStatus)
├── controller/          # Controllers (Appointment, Doctor, Patient, etc.)
├── entity/              # JPA Entities
├── exception/           # Custom exceptions
├── repo/                # Repositories (JPA)
├── service/             # Interfaces
├── service/impl/        # Implementations
├── util/                # Utility classes (Email, Dashboard, etc.)
├── view/                # PDF/Excel view generation
└── HealthCareExApplication.java
```

---

## 🛠️ Technologies Used

* Java
* Spring Boot
* Spring MVC
* Spring Security
* Hibernate / JPA
* Thymeleaf
* Maven
* Bootstrap

---

## 🔐 Security

* Role-based access control using Spring Security
* Roles:

  * Admin
  * Doctor
  * Patient
  * Staff

---

## 📊 Core Modules

### 📅 Appointment Management

* Book, update, cancel appointments
* Slot-based scheduling

### 👨‍⚕️ Doctor Management

* Add/edit doctors
* Assign specializations

### 👤 Patient Management

* Registration and profile handling

### 📄 Document Management

* Upload and manage medical documents

### 🧾 Invoice Generation

* Generate downloadable PDF invoices

---

## 📄 Reports & Exports

* PDF generation (Invoice, Specialization reports)
* Excel export for specialization data

---

## 🚀 How to Run

1. Clone the repository:

```bash id="ywmbjz"
git clone <your-repo-link>
```

2. Navigate to project:

```bash id="lp22oj"
cd Health-Care-
```

3. Run the application:

```bash id="jhjq8r"
mvn spring-boot:run
```

4. Open browser:

```id="hu2v7t"
http://localhost:8080
```

---

## ⚙️ Configuration

* Update `application.yml` for:

  * Database configuration
  * Email settings (if enabled)

---

## 🧪 Testing

* Includes repository and application-level tests
* Example:

  * `SpecializationRepositoryTest.java`

---



