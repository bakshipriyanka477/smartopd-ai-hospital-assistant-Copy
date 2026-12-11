# smartopd-ai-hospital-assistant-Copy
An AI-powered hospital OPD management prototype featuring a patient assistance chatbot, receptionist queue management dashboard, and hospital administration analytics with 7 operational KPIs.
# SmartOPD AI – Intelligent Hospital OPD Assistant

An AI-powered hospital OPD management prototype designed to improve patient assistance, receptionist workflows, and hospital administration through digital automation and operational analytics.

**Project:** SmartOPD AI – Intelligent Hospital OPD Assistant  
**Institution:** Chitkara Business School  
**Program:** MBA – Healthcare & Hospital Management  
**Hospital Scenario:** Aarogya Multispeciality Hospital  
**Project Type:** Academic Prototype

---

## 1. Project Overview

SmartOPD AI is a browser-based hospital outpatient department (OPD) assistant developed to demonstrate how artificial intelligence and digital tools can improve the patient experience and operational efficiency of a hospital.

The application brings together three important functions:

- Patient Assistance Chatbot
- Receptionist Queue Management Dashboard
- Hospital Administration Analytics Dashboard

The system helps patients access basic OPD information, assists reception staff with queue-related activities, and provides hospital administrators with operational performance indicators.

## 2. Key Features

### A. Patient Assistant

The Patient Assistant provides non-clinical information to patients, including:

- OPD timings and department information.
- Department locations and navigation assistance.
- Estimated waiting-time information.
- Appointment preparation checklists.
- General hospital facility information.
- Emergency-related redirection and safety guidance.

**Important:** The assistant is designed for administrative support only. It does not diagnose diseases, prescribe medicines, or replace qualified medical professionals.

### B. Receptionist Dashboard

The Receptionist Dashboard supports front-desk operations through:

- Patient queue monitoring.
- Walk-in patient token generation.
- Queue status updates.
- Patient waiting-status management.
- Drafting delay notifications for staff review.

### C. Hospital Admin Dashboard

The Hospital Admin Dashboard provides operational insights using synthetic OPD data.

It includes:

- Preloaded synthetic OPD visit and appointment records.
- CSV data upload functionality.
- Department-wise waiting-time analysis.
- Operational performance monitoring.
- Management-oriented summaries.

## 3. Seven Operational KPIs

The dashboard monitors the following seven key performance indicators:

| No. | KPI | Purpose |
|---|---|---|
| 1 | Average Waiting Time (AWT) | Measures the average time patients wait before consultation. |
| 2 | Average Consultation Time (ACT) | Measures the average duration of doctor consultations. |
| 3 | Total Turnaround Time (TAT) | Measures the overall time spent in the OPD process. |
| 4 | Appointment No-Show Rate | Measures the percentage of scheduled patients who do not attend. |
| 5 | Doctor Utilization | Evaluates doctor workload and utilization. |
| 6 | Walk-in to Scheduled Ratio | Compares walk-in visits with scheduled appointments. |
| 7 | Peak-Hour Congestion | Identifies periods of high patient volume and waiting pressure. |

These indicators support hospital administrators in identifying operational bottlenecks and opportunities for improvement.

## 4. Technology Stack

The prototype uses:

- **HTML5:** Application structure.
- **CSS3:** User interface and styling.
- **JavaScript:** Application functionality and data processing.
- **CSV Upload:** Importing OPD and appointment datasets.
- **Google Gemini API:** Optional AI-powered response integration.
- **Browser:** Runs as a standalone web application.

The application also supports an offline grounded mode using its built-in functionality.

## 5. How to Run the Project

1. Download or clone this repository.
2. Locate the main HTML application file.
3. Rename `ai_studio_code.html` to `index.html`, if required.
4. Open `index.html` in a modern web browser.
5. Navigate between the Patient Assistant, Receptionist Dashboard, and Hospital Admin Dashboard.

No additional installation or build process is required for the basic offline prototype.

## 6. AI Integration

The application includes an optional Google Gemini API integration for AI-powered responses.

The offline grounded mode can be used without an API connection.

For demonstrations requiring live AI responses, configure the API connection through
