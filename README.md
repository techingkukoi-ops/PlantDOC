# PlantDOC 2.0

A static, zero-build plant-care website with a Cloudflare Workers AI backend.

## Included

- Plant Doctor text symptom assessment.
- AI photo assessment using Cloudflare Workers AI Moondream 3.1.
- Follow-up Plant Doctor chat.
- Diagnosis history stored in the current browser.
- My Plants collection, soil-check reminders, export/import.
- Care planner and activity log stored in the current browser.
- Nursery workspace demo for local listings and local booking enquiries.
- Find Plants marketplace preview and Garden Store product discovery.

## Important limits before public launch

This project is a working static-site prototype, not a complete multi-user commerce platform.

- Plant collection, chat history, diagnosis history, care logs, demo nursery listings and demo booking requests use `localStorage`. They do not sync across devices and are not visible to other users.
- Marketplace sample nurseries/listings are illustrative. Do not represent them as verified sellers or live inventory.
- Booking requests currently save in the visitor's browser. They are not sent to a nursery.
- Nursery workspace is a local demo, not secure seller authentication or a shared admin dashboard.
- Amazon links are ordinary search links, not affiliate-tagged links. Join Amazon Associates, generate compliant tagged links, and add a clear affiliate disclosure before earning commissions.
- Premium/subscriptions and payment collection are not implemented.
- AI outputs are probabilistic educational guidance, not confirmed diagnoses. Users should verify before applying treatments.

For real nursery accounts, shared plant listings, image storage, booking delivery, role-based access, moderation and cross-device history, connect a backend such as Supabase and implement database policies before accepting real customer data.

## Deploy the website

1. Extract this ZIP.
2. Upload the contents of the `PlantDOC` folder (`index.html`, `style.css`, `script.js`, `README.md`, and `worker.js`) to the root of your GitHub repository. Do not upload an extra nested `PlantDOC` folder.
3. In GitHub, open **Settings → Pages** and publish from branch `main`, folder `/ (root)`.
4. Wait for GitHub Pages to publish the site. Copy its exact origin, such as `https://YOUR-USERNAME.github.io` (or your custom domain).

## Deploy the Cloudflare Worker

The file `worker.js` contains the complete backend code for `/diagnose`, `/diagnose-photo`, `/chat`, and `/health`.

1. Open the existing `plantdoc-api` Worker in Cloudflare.
2. Replace its current code with the complete contents of `worker.js`.
3. Confirm the Workers AI binding exists with variable name **AI**.
4. In Worker Settings → Variables, add a plain-text variable named **ALLOWED_ORIGIN** with the exact website origin from GitHub Pages, for example `https://YOUR-USERNAME.github.io`. Do not include a trailing slash or a page path. For a custom domain, use its origin instead.
5. Deploy the Worker.
6. Open `https://plantdoc-api.techingkukoi.workers.dev/health`. It should report `success: true` and list both model identifiers.
7. Test text diagnosis, photo diagnosis and chat from the live website.

The Worker uses:
- Text: `@cf/qwen/qwen3.8-27b`
- Vision: `@cf/moondream/moondream3.1-9B-A2B`

Cloudflare may change model availability, limits or pricing. Check the current Workers AI model catalogue and usage before a public launch.

## Photo requirements

- JPG, PNG or WEBP only.
- Maximum upload size: 5 MB.
- Use clear, well-lit images showing affected leaves and the whole plant where possible.
- The browser sends the image to your Cloudflare Worker for inference. This Worker code does not write the uploaded image to a database or object store.

## Before public launch checklist

- Set `ALLOWED_ORIGIN` to the exact production website origin.
- Add rate limiting / abuse protection to AI endpoints.
- Add a privacy notice explaining that photos are sent to Cloudflare Workers AI for analysis.
- Connect a secure shared database and authentication for nursery listings and bookings.
- Add seller verification, admin moderation, spam protection and consent for handling contact details.
- Replace sample listings with verified nursery content and permissioned images.
- Replace ordinary Amazon search links with approved affiliate URLs and a visible disclosure.
- Test on mobile, slow connections and real plant photos; review AI accuracy with horticulture expertise.
