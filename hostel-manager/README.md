# Hostel Manager

Offline hostel administration app built with HTML, CSS and vanilla JavaScript. No frameworks, server, CDN, or build step.

## Run
Extract the folder and double-click `index.html`. Data is saved in this browser's localStorage for this file origin. Use Settings → Download JSON backup regularly.

## Login
Default admin password: `admin123`. Change it in Settings after first login.

## Included
- Dashboard overview, occupancy, rent status and recent attendance
- Room management with duplicate-number and occupied-room deletion checks
- Tenant records, unique student IDs and seat allocation / transfer history
- Monthly bill generation (duplicate bills prevented), partial payments and due calculation
- Meal records and configurable meal rate
- Attendance, visitor log and complaint tracking
- CSV exports, print view, JSON backup and restore
- Light/dark theme and English/Bangla navigation labels

## Notes
This is a single-admin, single-browser offline app. It does not synchronize between computers or browsers. Clearing browser site data may erase records, so keep JSON backups. Sample records are not preloaded; add your real rooms and tenants. Security is suitable for a local demo/admin utility, not for public internet hosting or sensitive multi-user deployment.
