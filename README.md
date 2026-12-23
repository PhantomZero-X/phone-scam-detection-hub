# Phone Scam Detection Hub

Single-page, 100% client-side hub for checking suspicious phone numbers.
No backend, no database, no API key. The entered number is never stored.

## Features
- Phone input with +62 (Indonesia) / +1 (US) default country codes and automatic normalization (0812... -> +62812...)
- Live E.164 / national preview, format validity, and local pattern flags (explicitly not a spam score)
- 9 tools in 3 categories with checkbox multi-select:
  - Spam check & caller ID: Truecaller, Hiya (guide), Should I Answer?, tellows, WhoCallsMe
  - Built-in phone features: Google Phone, Samsung Smart Call (guides)
  - Official US reporting: FTC Do Not Call, FCC Consumer Complaints
- Category filter, Select All, Reset, Copy formatted number
- Caller ID spoofing disclaimer

## Run / deploy
Open `index.html` directly, or deploy the folder as a static site
(Vercel / GitHub Pages / Cloudflare Pages). No build step.
