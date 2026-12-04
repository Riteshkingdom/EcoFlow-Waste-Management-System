# EcoFlow — E-Waste Circularity Flow Prototype

A responsive, browser-based front-end prototype for demonstrating a campus e-waste circularity workflow.

## Run in VS Code

1. Download and extract `E-Waste-Circularity-Flow.zip`.
2. Open the extracted folder in Visual Studio Code.
3. Open `index.html`.
4. Install the **Live Server** extension (Ritwick Dey) if needed.
5. Right-click `index.html` and select **Open with Live Server**.
6. The site opens in your browser.

Alternative: in the VS Code terminal run `python -m http.server 8000` (Windows) or `python3 -m http.server 8000` (macOS/Linux), then visit `http://localhost:8000`.

No npm install or build step is required.

## New features in this version

- Two-step reporting flow: enter device details, view the recommendation, then enter the campus handover location.
- Rule-based routing:
  - Working device with normal battery → **Reuse**.
  - Minor issue or weak battery → **Repair then reuse**.
  - Not working but potentially repairable, minor/major issue, or weak battery → **Repair then reuse** after qualified assessment.
  - Beyond repair or swollen/damaged battery → **Responsible recycling / authorized handling**.
- Required campus location, optional landmark/collection point, and pickup or drop-off preference.
- Request is only saved after the handover location is entered and confirmed.
- Request details popup with handover details and a visual status timeline.
- Search and status filtering in request tracking.
- Admin status updates (Reported, Scheduled, Collected, Completed).
- CSV export from both tracking and admin pages.
- Browser localStorage persistence and responsive mobile layout.

## Demo flow for your presentation

1. Open **Report an item**.
2. Select a device, age, condition, and battery condition.
3. Click **Assess my item**. Show the suggested route.
4. Enter a campus location (for example, Hostel B or Academic Block), add an optional landmark, and choose pickup or drop-off.
5. Click **Confirm handover request**. The request is then saved and assigned an ID.
6. Open **Track requests** and click **Details** to show the handover information and progress timeline.
7. Open **Admin dashboard**, update its status, then export the demo records as CSV.

## Important limitations

- This is a front-end demonstration, not a deployed campus system.
- It does not include a Flask API, SQL database, login/authentication, or live Bennett University integration.
- Records are stored in the current browser's localStorage. They do not reach campus staff and clearing browser site data can remove them.
- Sample records and dashboard figures are illustrative.
- Recommendations are simple rules, not an AI model or certified technical assessment.
- A status update does not independently confirm physical collection or recycling.
- For a swollen or damaged battery, do not attempt repair or unnecessary handling; the demo flags it for appropriate authorized handling.

## Project structure

```text
E-Waste-Circularity-Flow/
├── index.html
├── css/
│   └── styles.css
├── js/
│   └── app.js
└── README.md
```
