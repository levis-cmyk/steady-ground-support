# Steady Ground Support

Confidential mental health and addiction support for people and families in Kenya. The site offers a private self-assessment, information on rehab referrals and family guidance, and a direct line to the team on WhatsApp.

> **In crisis?** Call the NACADA helpline on **1192** (toll-free, 24/7) or go to the nearest hospital emergency department. This site does not provide emergency or crisis intervention.

## What's on the site

- **Self-assessment** with two tracks, one for yourself and one for a loved one. Each has five scored questions, one safety question and a three-level result (lower, moderate or higher concern). Severe health or danger answers always give higher concern.
- **Services:** free initial consultation, rehab referrals, and family support guidance.
- **Books and guides:** *Journey to Freedom* (KES 500) and *Clinical Documentation Made Simple* (pricing on request).
- **WhatsApp contact** with a pre-filled message suited to each button.

The self-assessment is a screening prompt, not a diagnosis. It is not a validated clinical instrument.

## Privacy

The site has no backend or database. Quiz answers are processed in the browser and are not saved. After the quiz, the person chooses whether the WhatsApp message includes their answers and result level. Either message says which track was taken.

The page loads no third-party scripts, styles or fonts. Tailwind CSS is built into `styles.css`, and the two fonts are served from the `fonts/` folder, so visitors' browsers only talk to this site. Conversations started on WhatsApp are handled by WhatsApp and are subject to its terms.

## Built with

- HTML and vanilla JavaScript in a single file (`index.html`), plus a self-contained `404.html`
- [Tailwind CSS](https://tailwindcss.com/) v3, built into `styles.css`, plus custom CSS
- Zilla Slab and Work Sans, self-hosted in `fonts/` (SIL Open Font Licence, licences included)
- GitHub Pages for hosting

## Run it locally

You only need Node.js if you change the design (see below). To just view the site:

```bash
git clone https://github.com/levis-cmyk/steady-ground-support.git
cd steady-ground-support
python3 -m http.server 8000
```

Then open <http://localhost:8000>.

## Rebuilding the styles

`styles.css` is generated and committed, because GitHub Pages does not run a build. After you add or change any Tailwind class in `index.html`, rebuild it and commit the result:

```bash
npm install     # first time only
npm run build
```

## Editing the site

Almost everything is in `index.html`.

| To change | Look for |
| --- | --- |
| WhatsApp number | `WHATSAPP_NUMBER` (international format, no `+` or spaces). The same number is also written into the `href` of each WhatsApp button, the `<noscript>` banner and `404.html`, so that links still work without JavaScript. Search for the number and change every match. |
| Pre-filled WhatsApp messages | `MESSAGES` |
| Quiz questions and scores | `QUESTIONS` |
| Result thresholds and wording | `showResults()` |
| Colours | CSS variables under `:root` (and the copy in `404.html`) |
| Going live | Follow `LAUNCH.md` |

## Copyright

© 2026 Steady Ground Support. All rights reserved.
