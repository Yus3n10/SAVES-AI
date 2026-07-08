# SAVES AI

## Automatic License Plate Recognition System with Real-Time Vehicle Validation and Data Logging

SAVES AI is an Artificial Intelligence-powered Automatic License Plate Recognition (ALPR) system designed to automate vehicle identification, validation, and entry logging. The system detects license plates in real time, extracts plate numbers using Optical Character Recognition (OCR), validates registered vehicles against a database, and automatically records vehicle entry data through a web-based management system.

The project was developed as an undergraduate thesis for the Bachelor of Science in Computer Engineering program at the Technological University of the Philippines – Visayas. It demonstrates the application of artificial intelligence, computer vision, database systems, and web development to improve security, reduce manual processing, and streamline vehicle access control.

---

## Authors

This project was developed in collaboration by:

- **Ptheusen Geagoni** – Computer Engineer
- **Al Christian Kardinas** – Computer Engineering

---

## Features

- Real-time vehicle detection
- Automatic License Plate Recognition (ALPR)
- Optical Character Recognition (OCR)
- Vehicle validation against a registered database
- Automated vehicle entry and data logging
- Web-based monitoring dashboard
- Searchable vehicle records and history
- Real-time database management

---

## Technologies Used

### Programming Languages

- Python
- HTML
- CSS
- JavaScript
- SQL

### Frameworks and Libraries

- YOLO
- OpenCV
- TensorFlow
- Flask *(Replace if another framework was used.)*

### Database

- MySQL

### Development Tools

- Visual Studio Code
- Git
- GitHub

---

## System Workflow

```
Vehicle Approaches
        │
        ▼
Camera Captures Image
        │
        ▼
License Plate Detection (YOLO)
        │
        ▼
OCR Extracts Plate Number
        │
        ▼
Vehicle Validation
        │
        ├───────────────┐
        │               │
 Registered       Unregistered
        │               │
        ▼               ▼
Access Approved   Access Denied
        │
        ▼
Vehicle Information Logged
        │
        ▼
Dashboard Updates
```

---

## Objectives

- Automate vehicle identification and validation.
- Reduce manual data entry and processing.
- Improve the efficiency of vehicle access management.
- Maintain accurate and searchable vehicle records.
- Enhance security through automated monitoring and logging.

---

## Core Modules

- User Authentication
- Vehicle Registration
- License Plate Detection
- OCR Processing
- Vehicle Validation
- Data Logging
- Search and Reporting
- Administrative Dashboard

---

## Repository Structure

```text
SAVES-AI/
│
├── datasets/
├── models/
├── static/
├── templates/
├── screenshots/
├── app.py
├── requirements.txt
└── README.md
```

---

## Future Improvements

- Improve OCR accuracy under varying lighting conditions
- Support multiple simultaneous camera feeds
- Cloud database synchronization
- Mobile application integration
- RFID and QR code integration
- Email and SMS notifications
- Advanced analytics and reporting
- Face recognition for driver verification

---

## License

This project is intended for educational and portfolio purposes. Future licensing terms may be added as the project continues to develop.

---

## Contact

**Ptheusen Geagoni**

GitHub: https://github.com/Yus3n10

LinkedIn: *(www.linkedin.com/in/ptheuseng/)*