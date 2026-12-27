Dellivery – AI-Powered NDR Rescue & Delivery Recovery Platform

Recover failed deliveries. Reduce RTO. Improve customer experience.

Overview

Dellivery is an AI-powered delivery recovery platform designed to help logistics teams manage Non-Delivery Reports (NDR) and recover failed delivery attempts before shipments become Return to Origin (RTO).

The platform provides an operations dashboard, customer conversation simulation, intent detection, delivery rescheduling, address correction validation, and shipment resolution tracking.

It aims to make delivery recovery more efficient through intelligent automation and structured workflows.

Problem Statement

Failed delivery attempts can lead to increased logistics costs, customer dissatisfaction, and unnecessary Return-to-Origin (RTO) shipments.

Traditional delivery recovery processes often involve manual follow-ups, delayed customer communication, and inefficient issue resolution.

Dellivery aims to simplify this process through an automated and intelligent delivery recovery workflow.

Key Features

- NDR Management Dashboard: Monitor failed deliveries and shipment recovery status.
- Intent Detection: Identify customer responses such as rescheduling requests, prepaid requests, order denial, and opt-out messages.
- Customer Conversation Simulator: Simulate customer interactions for testing recovery workflows.
- Smart Rescheduling: Validate delivery dates and available time slots.
- Address Validation: Check required address details and demo pincode serviceability.
- STOP / Opt-Out Handling: Prevent further message attempts after a customer opts out.
- Agent Takeover: Allow operations agents to take control of conversations.
- Shipment Resolution: Support rescheduling, prepaid requests, address correction, and RTO workflows.
- Audit Logging: Maintain records of simulated shipment actions.
- Analytics Dashboard: Track NDR and delivery recovery metrics.

Technology Stack

Component| Technology
Backend| Python, FastAPI
Frontend| HTML, CSS, JavaScript
Database| SQLite
API| REST API
Intent Detection| Rule-based baseline
Testing| Python

Project Architecture

Dellivery/
│
├── app/
│   ├── main.py
│   └── static/
│       ├── index.html
│       ├── style.css
│       └── app.js
│
├── tests/
│   └── test_rules.py
│
├── requirements.txt
├── README.md
├── START_HERE.txt
└── .gitignore

Getting Started

1. Clone the repository

git clone https://github.com/rupalichavan25aiml07-cell/dellivery-ndr-rescue

2. Open the project folder

cd dellivery-ndr-rescue

3. Install dependencies

pip install -r requirements.txt

4. Start the application

uvicorn app.main:app --reload

5. Open in your browser

http://127.0.0.1:8000

Business Rules

The prototype incorporates important delivery recovery rules:

- Contact customers within the target 30-minute NDR response window.
- Do not schedule Sunday reattempts.
- Allow delivery slots from today through the next three days.
- Validate pincodes before accepting address corrections.
- Do not offer unauthorized discounts or promises.
- Send no more than one reminder.
- Immediately respect STOP / opt-out requests.
- Avoid sharing customer phone numbers and addresses with third-party AI services.
- Use idempotency keys for shipment update operations.

Note: Some of these are target business requirements and are not yet fully automated in this prototype.

Current Project Status

Prototype / MVP – Development Stage

The current version includes a working local demonstration with synthetic shipment records, a dashboard, basic intent detection, simulated customer conversations, validation rules, and simulated shipment updates.

Important Limitations

This repository currently contains a prototype, not a production-ready logistics integration.

- Uses synthetic demonstration data.
- Intent detection is currently rule-based, not a trained AI model.
- TMS integration is simulated; no live shipment updates are performed.
- Customer messaging is simulated; no real SMS or WhatsApp messages are sent.
- Pincode validation uses a small demonstration dataset.
- Production SLA scheduling and reminder enforcement still require implementation.
- Advanced multilingual NLP and real dataset evaluation are future improvements.

Future Enhancements

- Integrate a live Transport Management System (TMS).
- Develop an advanced multilingual AI intent detection model.
- Implement automated 30-minute SLA monitoring.
- Integrate approved WhatsApp/SMS communication services.
- Add secure authentication and role-based access.
- Use PostgreSQL for production data storage.
- Implement advanced analytics and performance monitoring.
- Evaluate the system using real NDR events and customer conversations.

Project Goal

To build an intelligent delivery recovery platform that reduces failed deliveries, minimizes RTO, improves operational efficiency, and creates a better customer experience.

---

Dellivery – Making Every Delivery Count.
