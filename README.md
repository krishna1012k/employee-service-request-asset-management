# IT Service Management (ITSM) Ticketing System

An enterprise-inspired IT Service Management (ITSM) application built using Node.js, Express.js, MongoDB, and REST APIs. The system enables organizations to manage incidents and service requests efficiently through ticket creation, priority assignment, status tracking, and role-based access control.

---

## Features

### Ticket Management

* Create and manage IT support tickets.
* Categorize incidents and service requests.
* Assign priorities based on issue severity.

### Incident Management

* Report technical issues and service disruptions.
* Track incidents from creation to resolution.
* Monitor ticket lifecycle and resolution status.

### Service Request Management

* Submit requests for software installations, access permissions, and IT services.
* Manage request approvals and fulfillment processes.

### Status Tracking

* Track tickets through multiple stages:

  * Open
  * In Progress
  * Resolved
  * Closed

### Role-Based Access Control

* Employee/User Portal
* Support Agent Dashboard
* Administrator Panel

### Admin Dashboard

* Monitor all active tickets.
* Assign tickets to support agents.
* View ticket statistics and progress.
* Manage users and support operations.

### RESTful API Integration

* Create, retrieve, update, and manage tickets through REST APIs.
* Efficient communication between frontend and backend systems.

---

## Technologies Used

* **Node.js** – Server-side runtime environment
* **Express.js** – Backend framework for API development
* **MongoDB** – NoSQL database for storing ticket and user data
* **JavaScript** – Application development
* **REST APIs** – Communication between client and server
* **Git & GitHub** – Version control and collaboration

---

## System Workflow

1. User creates a support ticket.
2. System assigns a priority level.
3. Support team reviews the ticket.
4. Ticket status is updated as work progresses.
5. Issue is resolved and ticket is closed.
6. Administrators monitor and manage the entire process through the dashboard.

---

## API Functionalities

### Create Ticket

* Submit new incidents or service requests.

### Retrieve Tickets

* View all tickets or specific ticket details.

### Update Ticket

* Modify ticket status, priority, and assigned personnel.

### Manage Users

* Role-based access and authorization.

---

## Database Structure

The application stores:

* User Information
* Ticket Details
* Priority Levels
* Status Updates
* Assignment Information

MongoDB provides flexible and efficient storage for handling large numbers of support tickets.

---

## Project Objective

The primary objective of this project is to simulate a real-world IT Service Management environment where organizations can efficiently manage incidents and service requests. The system follows core ITSM principles such as Incident Management, Service Request Management, and Ticket Lifecycle Management.

---

## Learning Outcomes

Through this project, I gained practical experience in:

* Full-Stack Web Development
* REST API Design and Development
* MongoDB Database Management
* Authentication and Authorization
* IT Service Management (ITSM) Concepts
* Software Development Life Cycle (SDLC)
* Problem Solving and System Design

---

## Future Enhancements

* Email Notifications
* SLA Tracking
* Automated Ticket Assignment
* Reporting and Analytics Dashboard
* Service Catalog Integration
* Real-Time Notifications

---

## Motivation Behind This Project

Organizations often struggle with managing IT incidents and service requests through emails and spreadsheets, resulting in delayed resolutions and lack of visibility. This project was developed to provide a centralized platform for handling support operations efficiently. By automating ticket management and tracking workflows, the system improves transparency, accountability, and overall service quality.
