# Automated Car Wash Controller (NI LabVIEW)

An embedded control system simulator for an automated car wash built in NI LabVIEW using a Queued Message Handler (QMH) architecture, global timing synchronization, and a server-side monitoring interface.

## Key Virtual Instruments
- **Primary Controllers (`src/main/`):** `Main VI.vi`, `TIMEGLOBAL.vi` (global timing state), and `washing machine server side.vi` (server-side control).
- **Car Wash Application (`src/car_wash_app/`):** `Car Wash.vi` (main UI & wash sequence), `Init UI.vi`, `Update Controls.vi`, `Count true in array.vi`, and `Get Washing Cluster Array.vi`.
- **Queue Engine (`src/car_wash_app/SupportVIs/Queues/`):** `Initialize Queues.vi`, `Initialize MHL Queue.vi`, `Initialize Washing Queue.vi`, `Enqueue.vi`, and `Dequeue.vi`.

## Repository Structure
``text
├── src/
│   ├── main/
│   └── car_wash_app/
├── docs/
│   └── project_report.pdf
└── README.md
``

## Tech Stack
- NI LabVIEW (Virtual Instruments, Queued Message Handler)