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

The page loads Tailwind CSS and Google Fonts from third-party servers. Conversations started on WhatsApp are handled by WhatsApp and are subject to its terms.

## Built with

- HTML and vanilla JavaScript in a single file (`index.html`)
- [Tailwind CSS](https://tailwindcss.com/) via CDN, plus custom CSS
- Zilla Slab and Work Sans from Google Fonts
- GitHub Pages for hosting

## Run it locally

No build step or dependencies to install.

```bash
git clone https://github.com/levis-cmyk/steady-ground-support.git
cd steady-ground-support
python3 -m http.server 8000
```

Then open <http://localhost:8000>.

## Editing the site

Everything is in `index.html`.

| To change | Look for |
| --- | --- |
| WhatsApp number | `WHATSAPP_NUMBER` (international format, no `+` or spaces) |
| Pre-filled WhatsApp messages | `MESSAGES` |
| Quiz questions and scores | `QUESTIONS` |
| Result thresholds and wording | `showResults()` |
| Colours | CSS variables under `:root` |

## Copyright

© 2026 Steady Ground Support. All rights reserved.
