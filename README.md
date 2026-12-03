# CommuTree – Residential Society Management Platform (Showcase)

> **Note:** This is a project showcase and architecture overview for work completed during my **6-month Full-Stack App Development Internship**. The source code is kept private due to company confidentiality.

🎥 **[Watch the 60-Second Demo Video](https://drive.google.com/drive/folders/1dGytc3X1O0EQM5ZXAyUzWkrKJGwWELpJ?usp=sharing)**

---

## Overview
**CommuTree** is a multi-role residential society management platform designed to digitize community operations, gate security, and maintenance billing. As the primary full-stack developer during my internship, I architected and built the **Flutter mobile app**, the **responsive admin panel**, and the **Node.js/MongoDB backend**.

---

## Core Modules & Features

### Mobile Application (Residents & Security Guards)
* **QR-Based Visitor Passes:** Residents generate time-bound visitor passes (`qr_flutter`) that security guards scan and log at the gate for entry/exit tracking.
* **Society Maintenance Billing:** Members view pending maintenance invoices, pay directly via UPI QR codes, and submit payment screenshots with UTR numbers for secretary verification.
* **Real-Time Communication:** Live updates via **Socket.io**, push notifications via **Firebase Cloud Messaging (FCM)**, notice boards, and member-to-member connection requests.
* **Role-Based Access:** Dynamic navigation and permissions tailored for residents, committee members, and security guards.

### Admin Panel (Web & Desktop)
* **Finance & Invoice Management:** Dashboard for society secretaries to configure bank/UPI details, generate maintenance bills, and manually verify/approve UTR payment submissions.
* **Rich-Text Notice Broadcasting:** Built-in rich-text editor (`flutter_quill`) for publishing formatted announcements to residents.
* **Community Administration:** Member approval queues, society directory management, and utility listings.

---

## System Architecture & Engineering Highlights

* **Scalable State & Routing:** Migrated the Flutter client from prototype state handling to **Riverpod** (`Notifier` / `AsyncNotifier`) paired with **GoRouter** for predictable state management and deep-linkable role-based routing.
* **Automated JWT Authentication:** Engineered a **Dio** networking layer using `QueuedInterceptorsWrapper` to automatically refresh expired JWT access tokens and retry queued API requests without logging users out.
* **Backend & Media Pipeline:** Built RESTful APIs using **Node.js, Express, and MongoDB/Mongoose**, integrating **Multer** and **Sharp** for server-side image compression and payment receipt uploads.
* **Self-Hosted Deployment:** Migrated database and API hosting from cloud sandboxes to a self-hosted **MongoDB** and **Node.js** instance running behind **Nginx/Plesk**.

---

## Tech Stack

| Layer | Technologies |
| :--- | :--- |
| **Mobile App** | Flutter, Dart, Riverpod, GoRouter, Dio, Socket.io, FCM, `qr_flutter` |
| **Admin Panel** | Flutter (Web/Desktop), `flutter_quill`, Dio, Socket.io |
| **Backend** | Node.js, Express.js, MongoDB, Mongoose, Multer, Sharp |
| **Infrastructure** | Linux (RHEL / Ubuntu), Nginx, Plesk, Self-hosted MongoDB |

---

## Contact
* **LinkedIn:** (https://www.linkedin.com/in/anant-agrawal-358612307?utm_source=share_via&utm_content=profile&utm_medium=member_ios)
* **GitHub:** (https://github.com/AnantAgrawal-cell)
* **Email:** mail2anantagrawal@gmail.com
* **LinkedIn:** [Your LinkedIn URL]
* **GitHub:** [Your GitHub Profile URL]
* **Email:** [Your Email Address]
