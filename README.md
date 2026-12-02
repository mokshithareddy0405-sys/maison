# MAISON PWA

A responsive, installable personal dashboard prototype.

## Run locally
Open `index.html` in a browser for a basic preview. For PWA install/offline support, serve the folder over HTTPS or localhost.

## Publish
1. Create a GitHub account and a new repository.
2. Upload all files in this folder to the repository root.
3. Sign in to Vercel and choose **Add New → Project**.
4. Import the GitHub repository. No build command is needed; set the output directory to `.` if prompted.
5. Deploy. Vercel will provide a public HTTPS URL.
6. Open that URL on your phone and laptop. Use the browser's **Install app** or **Add to Home Screen** option.

## Current limitations
- Data is stored in browser localStorage on each device. It does not sync between devices.
- There is no user login, cloud database, real push notification service, or AI tutor integration yet.
- The grade-point calculator uses the grading scale supplied by the user and is only an estimate pending confirmation of official repeat-course and rounding policies.
