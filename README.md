# GreenCampus UTHM Prototype

A browser-based interactive prototype for the GreenCampus UTHM student recycling application.

## Run it
1. Download/extract the project.
2. Open `index.html` in a modern browser (Chrome, Edge, Firefox).
3. No installation, server, or internet connection is required.

## Demo features
- Student dashboard and sustainability metrics
- Recycling submission: Plastic, Paper, Cans
- Quantity input and points estimate (10 points/item)
- Simulated station QR scan
- Mandatory photo evidence upload and preview
- Submission history and Pending/Approved/Rejected states
- Admin validation: approve (points awarded) or reject (0 points)
- Leaderboard and achievement milestones
- Local browser storage persistence
- Student/Admin role switch

## Prototype limitations
- QR scanning is simulated by a button; no camera or QR decoder is connected.
- Data is stored in the browser's localStorage on the current device. It is not a production database and is not shared between devices/users.
- Student/admin role switching is for demonstration only; there is no authentication or permission system.
- Seed demo data is included to make the dashboard and leaderboard look populated.
- Photo files are stored as browser data in localStorage; large photos may exceed storage limits.

## Points logic
Approved submissions receive `quantity * 10` points. Pending and rejected submissions receive no points.


## Daily Login Streak Rewards

The prototype now includes a daily login streak system:
- Opening the app for the first time on a calendar day records a check-in.
- Students receive 5 Green Points for each daily check-in.
- A consecutive 7-day streak awards an additional 25 Green Points.
- Missing a calendar day resets the current streak to 1 on the next visit.
- The current streak, best streak, active dates, and earned streak points are saved in browser local storage.
- The dashboard and Points & Achievements page display the streak and the last seven days of check-ins.

This is a front-end demonstration. The streak is stored per browser/device; a production multi-device application should store check-ins securely in a user account on a server.


## Static Recycling Bin QR Codes

The recycling submission flow now supports three fixed QR identifiers:
- Paper: `GCUTHM|BIN|PAPER|001` (QR-PAPER-001)
- Plastic: `GCUTHM|BIN|PLASTIC|001` (QR-PLASTIC-001)
- Tin/Cans: `GCUTHM|BIN|CANS|001` (QR-CANS-001)

The app displays generated QR labels for printing. Students use the camera scanner in the submission form. A recognized QR automatically fills and locks the recyclable category and bin station, preventing a mismatch between the scanned bin and submitted category. Only these three registered payloads are accepted.

The QR generation and camera scanning libraries are loaded from CDNs, so an internet connection is required. Camera access generally requires HTTPS or localhost. The static QR identifies the bin but does not independently prove that an item was deposited; photo evidence and admin validation remain in place. The prototype stores data in browser local storage; production deployment should validate QR submissions and user identity on a backend.
