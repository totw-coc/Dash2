# Study Space — Medical Learning Dashboard

A standalone, responsive study dashboard built with plain HTML, CSS, and JavaScript.

## Included features
- Pomodoro timer with focus, short break, long break, configurable durations, and automatic long-break cycles
- To-do list with completion tracking
- Study schedule with date, time, duration, and category
- Medical topic tracker organized by specialty, status, resource/guideline, and notes
- Flashcards with active recall and simple spaced-repetition scheduling (Again / Hard / Good / Easy)
- Educational clinical calculators: BMI, corrected sodium for hyperglycemia, anion gap, corrected calcium, MAP, and 4-2-1 maintenance-rate estimate
- Local PDF/document library using browser IndexedDB
- Seven-day study analytics
- JSON export/import backup for study data
- Responsive light-mode interface

## Run locally
Open `index.html` in a modern browser. No installation, build step, framework, external library, API key, or server is required.

## Publish on GitHub Pages
1. Create a GitHub repository (for example, `study-space`).
2. Upload `index.html` to the repository root. You may also upload this README.
3. Open **Settings → Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**.
5. Select your default branch (usually `main`) and folder `/ (root)`, then Save.
6. Wait for the deployment to finish. GitHub displays your website URL in the Pages settings.

## Data storage and privacy
- Tasks, schedule, flashcards, medical topics, settings, notes, and study history are saved in the browser's local storage.
- Uploaded PDF/document files are stored in browser IndexedDB.
- Data is local to that browser profile and device. It is not synchronized between devices.
- JSON backup/export includes study data but does not include the PDF/document library.
- Clearing browser storage can remove locally saved data. Export backups regularly.
- GitHub Pages hosts the static website; it does not receive the user's private study data.

## Clinical calculator disclaimer
The included calculators are educational aids only. Formulas may be approximations and may not reflect patient-specific factors or local practice. Verify all calculations, units, assumptions, and results independently and follow current institutional protocols before clinical use. The corrected sodium estimate uses 1.6 mmol/L per 100 mg/dL glucose above 100 mg/dL; alternative correction factors are used in some references. The 4-2-1 rule is a traditional maintenance-rate estimate, not a fluid prescription.
