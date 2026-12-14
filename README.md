# Automated Car Wash Controller (NI LabVIEW)

An embedded control system simulator for an automated car wash built in NI LabVIEW, featuring queue-based state handling, global timing synchronization, and a server-side monitoring interface.

## Repository Structure
``text
├── src/
│   ├── main/
│   │   ├── Main VI.vi                    # Primary controller Virtual Instrument
│   │   ├── TIMEGLOBAL.vi                 # Global timing synchronization VI
│   │   ├── washing machine server side.vi # Server-side control interface
│   │   └── Untitled 2.vi
│   └── car_wash_app/
│       ├── Car Wash.vi                   # Main car wash UI & state machine
│       ├── Init UI.vi / Update Controls.vi
│       ├── Count true in array.vi / Get Washing Cluster Array.vi
│       └── SupportVIs/Queues/            # MHL & washing queue helpers
├── docs/
│   └── project_report.pdf
└── README.md
``

## Tech Stack
- NI LabVIEW (Virtual Instruments, Queued Message Handler)
