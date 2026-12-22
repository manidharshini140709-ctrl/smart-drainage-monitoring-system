# Smart Drainage Monitoring System

A website prototype for monitoring drainage conditions, recording public complaints, and organizing maintenance information.

## Project Overview

The Smart Drainage Monitoring System is designed to provide a simple digital interface for viewing drainage status and managing drainage-related information. It brings monitoring, complaint registration, location records, reports, and maintenance records together in one website.

## Main Features

- **Dashboard:** Displays summary cards for saved locations, normal/warning/critical status, and complaints.
- **Live Monitoring:** Provides an interface for viewing sensor readings received from a compatible Arduino connection.
- **Drainage Locations:** Allows users to add, view, and manage drainage location details, including map coordinates.
- **Complaint Registration:** Records a complaint with its type, location, description, and reporter details.
- **Complaint Tracking:** Helps search complaints and view or update their status.
- **Emergency Priority:** Organizes reported issues by priority to help identify urgent cases.
- **Area-wise Reports:** Summarizes saved information by area.
- **Date-wise History:** Provides a way to review recorded readings and complaints by date.
- **Maintenance Records:** Stores cleaning, inspection, repair, and desilting entries.
- **Language Selection:** Includes language options in the website interface.

## Project Files

The website uses these three main files:

| File | Purpose |
|---|---|
| `index.html` | Website structure and page content |
| `style.css` | Website design and layout |
| `script.js` | Website interactions and application logic |

Keep all three files in the same folder. The file `index.html` should be in the root of the GitHub repository.

## Technologies Used

- HTML
- CSS
- JavaScript
- Browser Local Storage
- Leaflet / OpenStreetMap for map display
- Chart.js for charts
- Web Serial API for supported browser-to-device serial communication

Some external libraries and map tiles require an internet connection.

## Run the Website Locally

1. Download or clone this repository.
2. Open the project folder.
3. Start a local server in that folder. For Python, run:

   ```bash
   python -m http.server 8000
   ```

4. Open this address in a browser:

   `http://localhost:8000`

On Windows, if `python` is not recognized, try:

```bash
py -m http.server 8000
```

## GitHub Pages Deployment

1. Open the repository on GitHub.
2. Select **Settings → Pages**.
3. Under **Build and deployment**, choose **Deploy from a branch**.
4. Select branch `main` and folder `/ (root)`.
5. Save and wait for GitHub Pages to publish the site.

## Important Notes and Limitations

- This is a website prototype. It does not automatically contact a municipal office or submit complaints to a government system.
- Website records are stored in the browser's Local Storage. They are not automatically synchronized between different devices or browsers.
- Live sensor readings require compatible hardware, a suitable serial connection, and a supported browser. Without a connected device, the live readings section may remain waiting for data.
- The website expects serial data in the format configured in the JavaScript code.
- Browser location access requires user permission and a secure context such as `localhost` or HTTPS.
- A saved map location is a record; it does not mean that every saved drainage point is being monitored by a separate sensor at the same time.

## Future Improvements

- Add a secure backend database and user authentication.
- Connect multiple field sensors and store readings centrally.
- Add authorized municipal workflow integration.
- Improve complete translation across all website pages.
- Add notifications for urgent drainage conditions.

## Project Goal

To demonstrate how a simple web-based system can organize drainage monitoring information, public complaints, area reports, and maintenance records in one place.
