# TrialGuard

Never pay for a free trial you forgot about.

**Live site:** https://trialguard-2ug.pages.dev

TrialGuard is a small web app for tracking free trials. When you start a trial, you add the service, the trial length, the price, and which card it will charge. TrialGuard counts down to the charge and reminds you **2 days, 24 hours, and 1 hour** before it ends, asking whether you want to keep the membership or cancel.

- `index.html`: project home page (problem, solution, results)
- `app.html`: the TrialGuard app
- `presentation.html`, `takeaways.html`: final presentation slides

Plain HTML, CSS and JavaScript with no build step. Trials are saved in the browser's local storage; nothing is sent to a server.

Built by Dawson Mooney for BMIS 235.

## Install it like an app
Open the site on a phone or computer and choose **Install app** (in Safari: Share → Add to Home Screen).
It works offline, opens full screen, and puts a badge on the icon when a trial charges within 2 days.

## Automation
- **Paste a sign-up email** and TrialGuard fills in the service, trial length or end date, price, card (last 4 digits only) and cancel link.
- **Share to TrialGuard** from another app on Android once it's installed; the shared email is read the same way.
- **Pre-filled links**: `/app?name=Spotify&days=30&price=11.99&cycle=month` opens the form already filled in.
- **Remembers your cards** and suggests common services as you type.
- **Catches up**: if a trial ended while the app was closed, it asks whether you cancelled.
- **Add all to calendar** exports every upcoming trial with its three alarms; **Back up / Restore** moves your trials between devices.

- **Files**: `manifest.webmanifest`, `sw.js` and `icons/` make it installable and let it work offline.
