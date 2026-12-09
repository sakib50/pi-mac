# Pi MAC Associates — website redesign

A redesign concept for [pimacbd.com](https://pimacbd.com/): a single-page site with a cleaner structure and a light, technical look.

## What's here

| File | Purpose |
| --- | --- |
| `index.html` | The full page: hero, partners, about, services, products, expo, team and contact |
| `styles.css` | All styling, including mobile layouts |

No build step or dependencies. Open `index.html` in a browser to view it.

## Page structure

1. **Hero** with a rotating machine showcase and quick facts
2. **Partners** strip with all 18 manufacturer logos
3. **About** with the mission, a 4-step "How we work" process and company stats
4. **Services**: engineering, consultation, automation, installation and commissioning, modernization
5. **Products**: 30 items, filterable by process machinery, packaging machinery and raw materials, with search
6. **Expo** banner for BAPA Food Pro International Expo 2026
7. **Team** with the organizational chart
8. **Contact** details and an enquiry form that opens the visitor's email app

## Publish with GitHub Pages

1. Push these files to a repository.
2. In the repository, go to **Settings → Pages**.
3. Under **Build and deployment**, choose **Deploy from a branch**, select `main` and `/ (root)`, then save.
4. After a minute the site is live at `https://<your-username>.github.io/<repo-name>/`. Share that link with stakeholders.

## Notes before going live

- **Images** currently load from pimacbd.com. For production, download them into an `images/` folder and update the paths.
- **Logo** is a text wordmark placeholder. Replace it with a clean version of the official logo.
- **New copy** to confirm with Pi MAC: the service descriptions, the 4-step process, and the "reply within one working day" promise.
- **Contact form** opens the visitor's email app. A real form backend (for example Formspree) can replace this later.
- **Privacy policy** and **Terms of service** links in the footer are placeholders.
