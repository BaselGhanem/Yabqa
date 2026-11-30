# Yabqa | يبقى

A bilingual, responsive, buildless exploratory knowledge-sharing platform.

Open `index.html` through a static web server. No build dependencies.

## Included
- Arabic RTL and English LTR navigation and course content
- Nine illustrative courses, six subjects and three paths
- Search, subject filtering, saved items and sample reading lessons
- Local learning progress, private notes and demo completion certificate
- Contribution draft with YouTube URL validation
- Brand-specific generated editorial images

All sample titles are illustrative. No production accounts or submission backend is connected. Browser data remains local. Completion certificates are clearly non-accredited demo samples.

## Firebase integration boundary
The current content arrays and browser persistence live in `app.js`. Replace those adapters with Firestore and Authentication when production services are configured. Never expose service account credentials in client source. Review content and permissions server-side before publication.

GitHub Actions deploys the static root to GitHub Pages on pushes to main.
