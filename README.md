# FleetBook Serverless Booking System

## Overview
This project implements a serverless booking system using Azure services:
- Azure Service Bus (queue + topic)
- Azure Functions (booking validation)
- Azure Logic Apps (workflow automation)

---

## Workflow

1. User submits booking via client.html
2. Booking is sent to Service Bus queue
3. Logic App processes the message
4. Azure Function validates booking
5. Based on result:
   - Confirmed → Email + Topic (confirmed)
   - Rejected → Email + Topic (rejected)

---

## Files Included

- function_app.py → Azure Function logic
- requirements.txt → Python dependencies
- test-function.http → Function testing requests
- client.html → Web client
- local.settings.example.json → Example config (no secrets)

---

## How to Run Locally

1. Create virtual environment:
   python -m venv .venv

2. Activate:
   source .venv/Scripts/activate

3. Install dependencies:
   pip install -r requirements.txt

4. Start Azurite

5. Run function:
   func start

---

## Demo Video

https://youtu.be/vtP9SkpN4tU