# Air-Writing Project Planner — Personal PWA

A dark, offline-first planner customized around the user's M.Tech final-year Air-Writing recognition project.

## Preloaded
- Air-Writing project learning roadmap from December 2026 through October 2027, adapted to continuous multilingual fingertip air-writing recognition.
- Each roadmap week expands into a seven-day learning pattern, with an individual completion checkbox for every project-learning day.
- Daily project checkmarks persist locally, remain checked when you reopen the week, and are included in JSON backups.
- Morning routine: 5:30 AM wake-up, 6:30–7:30 AM gym on Monday/Wednesday/Friday, then bath, tiffin and college preparation.
- Weekly college-slot transcription with only likely project-learning windows highlighted. Verify all class times against the official timetable.

## Left blank for the user
- To-do list starts empty.
- No M.Tech subject timetable, Deep Learning semester-project tasks, placement tasks, personal goals, or extra project workspaces are prefilled. Add these yourself.

## Privacy and storage
No account, analytics, cloud sync, tracking, or external API calls. Tasks, morning-routine checkboxes, and project day-by-day completion checkboxes are stored in browser localStorage on each device. Android and iPhone storage are separate. Clearing browser/site data may erase local tasks; export backups regularly. This is not password-protected.

## Run locally
Serve this folder over localhost or HTTPS. For example:
```bash
python -m http.server 8000
```

## GitHub Pages
1. Create a repository (public for the free GitHub Pages route).
2. Upload the contents of this folder to the repository root.
3. Settings → Pages → Deploy from a branch → `main` → `/ (root)`.
4. Open the published HTTPS URL and install from Chrome on Android or Safari on iPhone.

The app source and URL are public with a public GitHub repository; personal entries stay in each device's browser storage and are not sent to GitHub.
