<div align="center">

# Addis Fun Planner

**Plan the perfect hangout in Addis Ababa: restaurants, activities and events matched to your vibe, budget and crew.**

[![Live Demo](https://img.shields.io/badge/Live_Demo-Visit_Site-2ea44f?style=for-the-badge&logo=googlechrome&logoColor=white)](https://tekuami.vercel.app)

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white) ![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat-square&logo=css3&logoColor=white) ![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black) ![Leaflet](https://img.shields.io/badge/Leaflet-199900?style=flat-square&logo=leaflet&logoColor=white) ![PWA](https://img.shields.io/badge/PWA-5A0FC8?style=flat-square&logo=pwa&logoColor=white) ![Vercel](https://img.shields.io/badge/Vercel-000000?style=flat-square&logo=vercel&logoColor=white)

🔗 **Live:** [tekuami.vercel.app](https://tekuami.vercel.app)

</div>

---

## Overview

Addis Fun Planner helps friends, couples and families decide where to go and what to do in Addis Ababa. Pick a vibe, set your budget and group size, and it builds a plan for the day, with places on a map and a fair way to split the bill.

## Features

- 🎯 **Vibe-based planning**: choose the mood of the outing (chill, adventurous, romantic and more)
- 💰 **Budget control**: set a per-person budget and see options that fit it
- 👥 **Group details**: number of people, occasion, day and time, preferred area and distance
- 🍽️ **Food and activities**: filter by cuisine and activity type, with kid-friendly and "new places only" options
- 🏨 **Stays**: optional hotel suggestions, including places with a pool
- 🗺️ **Interactive map**: every stop shown on a Leaflet map
- 🎡 **Decision wheel**: spin to settle "where should we go?"
- 🧾 **Bill splitter**: split the total, with tips, across the group
- 📤 **Share**: send the plan to your friends
- 📱 **Installable PWA**: works like an app on your phone, with offline support
- 🌗 **Light and dark themes**

## Tech stack

A single-page progressive web app with no build step:

- `index.html`: the whole app (HTML, CSS and vanilla JavaScript)
- `sw.js` and `manifest.webmanifest`: service worker and install manifest
- `vendor/leaflet`: map library, bundled locally
- `vercel.json`: hosting configuration

## Run locally

```bash
git clone https://github.com/Riham-Awol/Tekuami.git
cd Tekuami
python3 -m http.server 8000
# open http://localhost:8000
```

## Deployment

Deployed on **Vercel** as a static site. Any push to the default branch redeploys it.

---

## 👩‍💻 Author

**Riham Awol**: Full-Stack Developer

[![GitHub](https://img.shields.io/badge/GitHub-Riham--Awol-181717?style=flat-square&logo=github)](https://github.com/Riham-Awol) [![Portfolio](https://img.shields.io/badge/Portfolio-Visit-E11D48?style=flat-square&logo=googlechrome&logoColor=white)](https://portfolio-psi-five-pybfliaesh.vercel.app)
