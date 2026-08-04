# Smart Truck Monitoring & Inventory Management System

## About the Project

This project was developed to automate truck monitoring and inventory management at construction sites. In many places, truck entries and exits are recorded manually, which is time-consuming and prone to errors. The goal of this project is to detect trucks from CCTV footage, recognize their number plates, maintain records automatically, and provide a simple dashboard for monitoring daily operations.

The system uses computer vision and OCR to reduce manual work and improve the accuracy of record keeping.

---

## Features

- Detects trucks from CCTV footage using YOLOv8
- Counts trucks automatically in real time
- Recognizes vehicle number plates using Tesseract OCR
- Stores truck details with date and time
- Displays live monitoring through a Flask dashboard
- Generates daily reports for truck movement
- Helps maintain inventory records without manual entry

---

## Tech Stack

- Python
- Flask
- YOLOv8
- OpenCV
- Tesseract OCR
- HTML
- CSS
- JavaScript

---

## How it Works

1. The CCTV video is processed frame by frame.
2. YOLOv8 detects trucks in each frame.
3. When a truck is detected, the number plate is extracted.
4. Tesseract OCR reads the number plate.
5. The detected information is stored in the database.
6. The dashboard displays truck counts and vehicle details in real time.
7. At the end of the day, a report is generated automatically.

---

## Project Structure

```
Smart-Truck/
│
├── app.py
├── best.pt
├── static/
├── templates/
├── database/
├── reports/
├── requirements.txt
└── README.md
```

---

## Installation

Clone the repository

```bash
git clone https://github.com/your-username/Smart-Truck.git
```

Move to the project folder

```bash
cd Smart-Truck
```

Install the required packages

```bash
pip install -r requirements.txt
```

Run the project

```bash
python app.py
```

Open the browser and visit

```
http://127.0.0.1:5000
```

---

## Results

- Truck detection accuracy: **95%+**
- Number plate recognition accuracy: **90%+**
- Automated truck counting
- Reduced manual record keeping
- Real-time monitoring through a web dashboard

---

## Future Improvements

- GPS tracking of trucks
- Material type detection (sand, aggregate, etc.)
- Multiple camera support
- Cloud database integration
- Email report generation
- Analytics dashboard with charts

---


## Author

**Komal Kadam**
**Paras Jagadale**
B.Tech Information Technology

Vishwakarma Institute of Technology, Pune
