# LRUN Manual Test Plan

Configure Firebase Google sign-in and authorize the test domain first. Run these checks on a GPS-enabled device over HTTPS or localhost. Record actual results before submitting.

| # | Test | Expected result | Result |
|---|---|---|---|
| 1 | Open LRUN signed out. | The sign-in screen is shown, the tracker stays hidden, and tracker controls cannot be used. | Not run |
| 2 | Select **Continue with Google** using a new Google account, then refresh. | The first sign-in creates the account; after refresh the authenticated user can enter the tracker without signing in again. | Not run |
| 3 | Sign out while signed in. | The tracker is hidden and the sign-in screen returns; active tracking is stopped. | Not run |
| 4 | Change theme while signed out, reload, then sign in. | The selected light/dark theme remains selected on the sign-in page and tracker. | Not run |
| 5 | Allow location access, start an activity, and wait for an accurate GPS fix. | The map centers on the device, tracking is active, and valid movement updates route, distance, and elapsed time. | Not run |
| 6 | During an activity, use a location fix with accuracy worse than 50 meters. | A weak-signal message appears; that fix adds no route point or distance. | Not run |
| 7 | Pause an activity, wait, then resume it. | The timer and route stop while paused; resuming continues the same activity. | Not run |
| 8 | Deny location access when starting an activity. | An explanatory permission message appears and no route point is recorded. | Not run |
| 9 | Finish an activity and confirm saving. | The activity appears in Saved activities with its summary and route. | Not run |
| 10 | Refresh after saving an activity. | The saved activity remains available in the history for the same signed-in account. | Not run |
| 11 | Sign out, then sign in as a different Google user on the same browser. | The other user's activity list is not shown. | Not run |
| 12 | Disable browser storage or provide invalid saved data, then reload. | The app reports that saved data could not be read or written rather than silently reporting success. | Not run |
| 13 | Leave Firebase configuration as placeholders or use an unauthorized domain. | The tracker remains locked and an actionable sign-in configuration error is shown. | Not run |
