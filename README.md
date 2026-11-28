# LRUN

LRUN is a one-page, mobile-friendly community walking and running tracker. Its core feature is recording an outing with GPS, showing the route and activity stats, then saving the activity in the browser.

LRUN is a static web app that uses Firebase Authentication for Google sign-in. Tracking remains in the browser: completed activities are stored on the current device and separated by signed-in Google account. There is no LRUN activity server or cross-device activity synchronization.

## Community Problem and FR-01

**Draft problem statement:** In a local community, people who walk or run for exercise can struggle to keep a consistent record of their route, distance, and time because notes are easy to forget. A simple tracker can save the activity on the device while Google sign-in separates users' histories on a shared browser.

**FR-01:** A community member can record a walk or run with GPS, view its route, distance, and duration, and save the activity on the device so it is still available after a page refresh.

The community wording is a draft. Replace it with your actual barangay, school, or organization and validate the need with a community member or classmate before submitting.

### Acceptance criteria

1. With location permission and a usable GPS fix, starting an activity shows the route, distance, and elapsed time.
2. GPS fixes with accuracy worse than 50 meters do not add a route point or distance and show a weak-signal message.
3. Pausing stops tracking and the timer; resuming continues the same activity.
4. Finishing an activity saves its summary and route locally, and the saved activity remains available after refreshing the page.
5. Denied or unavailable location access shows an explanatory message instead of recording a fabricated route.
6. Google sign-in is required before the tracker is available; a first sign-in creates the user's account.
7. The light/dark theme preference remains selected after a page refresh.

See [PROJECT_BRIEF.md](PROJECT_BRIEF.md) for the pitch, users, and architecture, and [TEST_PLAN.md](TEST_PLAN.md) for a manual test table.

## Main Feature

LRUN supports the FR-01 workflow: start, pause, resume, and finish one walk or run; view its GPS route and stats; and keep completed activities in local storage. Map, direction, and activity-summary controls support that workflow.

## Key Features

- Run and walk activity modes
- Live GPS location and interactive route map
- Distance, elapsed time, pace, and GPS accuracy indicators
- Device direction support using GPS movement or compass data
- Start, pause, resume, and finish controls
- Confirmation and custom naming prompts for saved activities
- Saved activity history with rename and view actions
- Route summary cards displayed in-browser and downloadable as PNG images
- Responsive intro and activity screens for mobile, tablet, and desktop devices
- Google sign-in and account creation through Firebase Authentication
- Browser-local data storage, scoped to the signed-in account on this device
- Persistent light and dark themes

## Technologies Used

- HTML5
- CSS3
- Vanilla JavaScript
- Web Geolocation API
- Device Orientation API
- HTML Canvas API
- Browser Local Storage
- Firebase Authentication (Google provider)
- [Leaflet](https://leafletjs.com/) 1.9.4
- [OpenStreetMap](https://www.openstreetmap.org/) map tiles

No JavaScript package manager or build tool is currently required.

## Project Structure

```text
LRUN/
├── index.html       # Application markup, styles, and tracking logic
├── lrun-logo.png    # LRUN logo displayed by the intro screen
├── README.md        # Project documentation
├── PROJECT_BRIEF.md # One-page project brief
├── PROMPT_LOG.md    # AI-use log
├── TEST_PLAN.md     # Manual acceptance test table
└── .gitignore       # Files and folders excluded from Git
```

The `lrun-logo.png` file must remain in the project root beside `index.html` because the page uses a relative image path.

## Configure Google Sign-In

Google sign-in must be configured before the app can be used:

1. Create a Firebase project and register a web app.
2. In Firebase Console, open **Authentication** > **Sign-in method** and enable **Google**.
3. Copy the Firebase web app configuration (`apiKey`, `authDomain`, `projectId`, and `appId`).
4. In `index.html`, replace the `YOUR_...` values in the `LRUN_FIREBASE_CONFIG` object with those values.
5. In Firebase **Authentication** > **Settings**, add `localhost` and your deployed site domain to **Authorized domains**.

The Firebase web configuration is public client configuration, not a private key. Do not put service-account credentials in this page. Firebase creates a user on their first successful Google sign-in. If the configuration is missing or invalid, LRUN keeps the activity tracker locked and shows an error.

## Prerequisites

- A configured Firebase project with Google sign-in enabled
- A modern browser with location support
- An internet connection for Firebase, Leaflet, and OpenStreetMap map tiles
- A local web server for development and testing

Browser location access is most reliable over HTTPS or localhost. Opening `index.html` directly with a `file://` URL may prevent GPS access or restrict browser storage.

## Installation

1. Clone the repository:

   ```powershell
   git clone https://github.com/lloydtagob16-cmd/Lrun.git
   cd Lrun
   ```

2. Keep `index.html` and `lrun-logo.png` together in the project root.

3. Complete [Google sign-in configuration](#configure-google-sign-in).

No package installation or build step is required.

## Run Locally

### Using Python

If Python is installed, run:

```powershell
python -m http.server 8000
```

Open `http://localhost:8000` in a browser.

### Using VS Code

1. Open the project folder in VS Code.
2. Install the Live Server extension, if it is not already available.
3. Select **Go Live** or open `index.html` with Live Server.
4. Configure Firebase and authorize `localhost` as described above.
5. Open the page, select **Continue with Google**, and allow location access when prompted.

## How to Use

1. Sign in with Google; the first sign-in also creates the account.
2. Allow location access.
3. Select **Run** or **Walk**.
4. Select **Start activity** and keep the device with you while moving.
5. Use **Pause** and **Resume** when needed.
6. Select **Finish** and confirm that the activity should be saved.
7. Enter a name for the activity or use the generated default name.
8. Open **Saved activities** to view, rename, or download a summary image.
9. Use the fixed **Light mode** / **Dark mode** button to switch themes; your choice is saved in this browser.

GPS readings vary by device and environment. LRUN ignores location fixes with accuracy worse than 50 meters and filters very small movements and likely large jumps before calculating route distance.

## Saved Data and Privacy

Completed activities, including route coordinates and summary details, are stored in browser local storage under a key scoped to the signed-in Firebase user. Data is device- and browser-specific and is not uploaded to an LRUN activity server or synchronized between devices. The theme preference is also saved locally and is not tied to an account.

Google authentication is handled by Firebase. The application requests map tiles from OpenStreetMap and loads Leaflet from unpkg. Saved activities remain in local storage and are not sent to those services.

Clearing browser site data will remove saved activities. The app may not retain data when private browsing or strict browser storage settings are used.

## Deployment

The project can be hosted as a static site, including with GitHub Pages.

1. Push `index.html`, `lrun-logo.png`, `README.md`, and `.gitignore` to the repository.
2. Finish [Google sign-in configuration](#configure-google-sign-in) and add the GitHub Pages domain to Firebase's authorized domains.
3. On GitHub, open **Settings** > **Pages**.
4. Under **Build and deployment**, select **Deploy from a branch**.
5. Choose the desired branch and the repository root folder.
6. Save the settings and wait for the deployment to finish.
7. Open the HTTPS URL shown in the Pages settings.

HTTPS is recommended for GPS permissions on phones. GPS tracking also requires an internet connection for the map library and map tiles.

## Customization

- Edit the `<style>` section in `index.html` to change colors, spacing, or responsive layout.
- Edit the page markup to change labels and controls.
- Edit the JavaScript in `index.html` to adjust tracking, filtering, storage, or summary behavior.
- Replace `lrun-logo.png` with another logo using the same file name, or update its relative image path.

## Limitations

- Activity data is available only in the browser on which it was saved.
- Firebase is required for account sign-in; there is no LRUN activity backend, cloud backup, or cross-device synchronization.
- Distance and route accuracy depend on the device GPS and its surroundings.
- Compass permission and orientation behavior vary by browser and operating system.
- Map tiles require internet access and are supplied by OpenStreetMap.
