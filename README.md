# Sahib Real Estate Advisors – Website

Single-page site (Tailwind CDN + vanilla JS). No build step.

## Before going live
Replace these placeholders in `index.html`:
- `WA_NUMBER`, `TEL_NUMBER` (config block at top of script, and `tel:` links)
- `WEB3FORMS_KEY` (get a free key at https://web3forms.com)
- Office address, phone number, RERA numbers (`[PENDING / ...]`)
- Photo URLs in the `PROPERTIES` array (verify they load)
- Show "RERA Registered" / RERA numbers only once they are actually issued.

## Deploy
Push to GitHub, then import the repo in Vercel (framework preset: Other). Every push to `main` redeploys.
