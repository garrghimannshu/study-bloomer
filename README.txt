STUDY BLOOMER — FREE STUDY PLANNER PWA (TEMPORARY NAME)

PACKAGE CONTENTS
- index.html: responsive study planner and its local features
- manifest.webmanifest: installable app metadata and icons
- sw.js: offline app-shell cache and update lifecycle
- icons/: vector and raster app icons

FEATURES INCLUDED
- Guest/local use without registration
- JEE dashboard with Physics, Chemistry and Mathematics ready by default
- Add, rename and remove subjects; add custom chapter names and track status
- Timetable, focus timer, revision planner and in-app reminders
- Daily study goals, mock-test log, quick notes and backlog
- Study statistics, charts and streak view
- JSON backup and restore
- PWA install metadata, offline app shell, and update prompt

IMPORTANT LIMITATIONS — READ BEFORE PUBLIC RELEASE
1. Study records are stored locally in the browser on each device. They do not automatically sync between devices.
2. This package does NOT contain secure student accounts, password authentication, a cloud database, or cloud sync. These require a separately configured backend and security rules. Do not advertise account/cloud-sync functionality until implemented and security-tested.
3. Reminders are listed in the app. Browser notifications are permission-based and are not guaranteed to fire when the app is closed.
4. A PWA requires HTTPS hosting. This package is not yet deployed to a public URL.
5. A PWA install is not the same as a Google Play Store listing. Store packaging, policy checks and review are separate.
6. This package has been syntax-checked and statically reviewed. Real-device, multi-browser and production hosting tests remain necessary.

LOCAL TESTING
Run a static web server from this folder, then open the local HTTP URL in a modern browser. Service workers do not run from file:// URLs.

DEPLOYMENT
Upload the contents of this folder to an HTTPS static host. Keep the folder structure intact. Open the hosted URL in Chrome and use Install app / Add to Home screen when offered.

UPDATES
The service worker cache version is studybloomer-shell-v2. Increment CACHE_NAME for each future release. Existing localStorage data is not deleted by service-worker cache updates. Users should still keep periodic JSON backups.

DATA COMPATIBILITY
The existing local storage key studybloom_v1 is intentionally retained so existing StudyBloom browser data can continue to load after the temporary display-name change.
