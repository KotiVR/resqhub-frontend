# 🚨 ResQHub – Emergency Help and Rescue Assistance Web Application

A web-based **Emergency Help and Rescue Assistance Application** designed to provide quick access to emergency services, nearby hospitals, SOS support, and essential first-aid guidance through a centralized platform.

---

## 📖 Overview

ResQHub is developed to help people access important emergency resources during critical situations. Finding the right emergency contact, locating nearby hospitals, or knowing what to do before professional help arrives can be difficult when time matters.

The application brings these resources together in one place. It provides access to emergency contacts, location-based hospital information, SOS support, and basic first-aid and CPR guidance for situations such as burns, choking, fractures, injuries, and heavy bleeding.

The project focuses on:

- Centralized access to emergency services
- Location-based discovery of nearby hospitals and rescue facilities
- SOS alert support
- First-aid and CPR awareness
- Emergency preparedness and public safety

---

## ✨ Features

- 🚑 **Emergency Services** – Access essential emergency service information, including ambulance, police, and fire services.
- 🆘 **SOS Alert** – Submit and log SOS alerts through the application.
- 🏥 **Nearby Hospitals** – Find nearby hospitals using map and location-based services.
- 🩹 **First-Aid Guides** – Access basic guidance for burns, choking, fractures, injuries, and heavy bleeding.
- ❤️ **CPR Guidance** – View basic CPR-related guidance for emergency preparedness.
- 👤 **Emergency Profile** – Store and manage emergency-related user information.
- 📞 **Emergency Contacts** – View and manage emergency contact information.
- 🛠️ **Admin Panel** – Provides administrative interface and management functionality.

---

## 🛠️ Technologies Used

### Frontend
- React
- Vite
- JavaScript
- HTML
- CSS

### Backend
- Python
- FastAPI
- SQLAlchemy

### Database
- PostgreSQL

### Maps and Location
- OpenStreetMap

### Deployment
- Render (Static Site for frontend)
- Render (Web Service for backend)
- Render PostgreSQL (database)

---

## 🏗️ System Architecture

ResQHub follows a **three-tier full-stack architecture**:

```text
                 User (Browser)
                       |
                       v
             React Frontend (Vite)
                 Hosted on Render
                       |
                 REST API Requests
                       |
                       v
              FastAPI Backend (Python)
                 Hosted on Render
                       |
                 SQLAlchemy ORM
                       |
                       v
                PostgreSQL Database
                  Hosted on Render
```

### Frontend

The frontend is developed using **React and Vite**. It provides the application interface and pages for:

- Emergency contacts
- First-aid guides
- Map and nearby hospitals
- Emergency profile
- Admin panel

The frontend communicates with the backend through REST API requests.

### Backend

The backend is developed using **FastAPI (Python)**. It handles:

- Emergency contacts API
- SOS alert logging
- Emergency profile storage
- Nearby hospital lookup using OpenStreetMap

### Database

**PostgreSQL** is used to store application data. SQLAlchemy ORM is used for database interaction.

The database stores:

- Emergency contacts
- User profiles
- SOS logs
- First-aid guide data

---

## 🔄 Data Flow

```text
User Action
     |
     v
React UI (Admin Panel / Forms)
     |
     v
HTTP Request (fetch)
     |
     v
FastAPI REST API
     |
     v
SQLAlchemy ORM
     |
     v
PostgreSQL Database
     |
     v
Response
     |
     v
Frontend UI Update
```

---

## 💻 System Requirements

### Software Requirements

- Operating System: Windows / Linux / macOS
- Web Browser: Google Chrome, Mozilla Firefox, Microsoft Edge, or Safari
- Frontend: React (Vite)
- Backend: FastAPI (Python)
- Database: PostgreSQL
- Programming Languages: Python, JavaScript, HTML, CSS

### Hardware Requirements

- Processor: Intel Core i3 or higher
- RAM: Minimum 4 GB (8 GB recommended)
- Storage: At least 20 GB free disk space
- Device: Desktop / Laptop / Smartphone
- Internet Connection: Required to access the web application and external APIs

---

## 🚀 Deployment

The application components are deployed using **Render**:

| Component | Deployment |
|---|---|
| Frontend | Render Static Site |
| Backend | Render Web Service |
| Database | Render PostgreSQL |

---

## 🎯 Project Objectives and Outcomes

ResQHub aims to:

- Develop a web-based emergency help and rescue assistance application.
- Provide quick access to essential emergency services.
- Help users locate nearby hospitals and rescue facilities.
- Make first-aid and CPR guidance accessible.
- Support faster access to emergency resources and improve public safety awareness.

The project demonstrates the integration of a React frontend, FastAPI backend, PostgreSQL database, and location-based services in a full-stack web application.

---

## 🔮 Future Enhancements

The following enhancements are proposed for future development:

- **Real-Time GPS Tracking** – Enable live location sharing during emergencies.
- **Push Notifications & Alerts** – Send instant alerts to emergency contacts and nearby responders.
- **AI-Based Emergency Detection** – Detect possible accidents using sensors or unusual activity.
- **Voice Command / Hands-Free SOS** – Allow users to trigger SOS through voice commands.
- **Emergency Services Integration** – Integrate with ambulance and police services.
- **Offline Mode** – Make essential features available without an internet connection.
- **Mobile Application** – Develop native Android and iOS applications.
- **Enhanced Security** – Improve data privacy through stronger authentication and encryption.

---

## 🤝 Contributing

Contributions are welcome!

1. Fork the repository.
2. Create a new branch:

```bash
git checkout -b feature-name
```

3. Commit your changes:

```bash
git commit -m "Add new feature"
```

4. Push to GitHub:

```bash
git push origin feature-name
```

5. Open a Pull Request.

---

## 👨‍💻 Project Team

- **K. Koti Venkateshwar Reddy**
- **K. Jaswanth**
- **K. V. P. Yaswanth Reddy**
- **S. M. M. Samiullah**
- **Mahesh Lakki Reddy**

---

## ⭐ Support

If you find this project useful, consider giving the repository a ⭐ on GitHub.

---

## 📜 License

This project is licensed under the **MIT License**.

Copyright (c) 2026 ResQHub contributors.

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies
of the Software, and to permit persons to whom the Software is furnished to
do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
