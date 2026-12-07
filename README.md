# Stagehand — support & privacy

Public support and privacy pages for the Stagehand iOS app, served via GitHub Pages.
The app's source lives in a separate private repository; this repo holds only the
documents that must be publicly reachable for TestFlight and App Store review.

- Support: https://stephen20020.github.io/stagehand-support/support.html
- Privacy: https://stephen20020.github.io/stagehand-support/privacy.html

Contact: wheelerstephen2002@gmail.com

## Updating

Edit the HTML, commit to `main`, push. GitHub Pages republishes in about a
minute (repo → Actions shows the "pages build and deployment" run).

**Don't rename `support.html` or `privacy.html`.** The app links to those exact
addresses (`StageHand/Config/AppInfo.swift` in the app repo), and App Store
Connect lists them too. A rename breaks both until a new app build ships.
