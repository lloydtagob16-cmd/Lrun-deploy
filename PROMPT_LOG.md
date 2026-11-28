# AI Prompt Log

Record each prompt used while developing LRUN. Keep this log with the project and add an entry for every later prompt.

| # | Prompt / request | AI-assisted work | Review or test |
|---|---|---|---|
| 1 | “Find and fix an issue related to gps.” | Updated the GPS tracking flow so the Pause control becomes available after a location fix and status text reflects signal quality. | Reviewed the code diff; whitespace check passed. |
| 2 | “make my code related this” — adapt the existing GPS tracker to meet the course assignment requirements. | Framed LRUN around FR-01, added an in-app community tracker description, and documented the project brief and manual acceptance tests. | Review the draft community problem with a real community member; run the cases in `TEST_PLAN.md` on a GPS-enabled device. |
| 3 | “make a log in before using my apps a user need to sign in or sign up google account and add feature to my apps available night mode and light mode” | Added a Firebase Google sign-in gate, account-scoped local activity storage, sign-out, and persistent light/dark theme controls; documented Firebase setup and added test cases. | Verified the unconfigured state remains locked, the theme toggle works, and no editor diagnostics or whitespace errors remain. Complete Firebase setup and test a real Google sign-in before deployment. |
