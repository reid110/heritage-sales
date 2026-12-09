# Heritage Project: sales page

The public page that sells done-for-you family history websites (planned at get.heritageproject.us).
It's a static site: `index.html` plus the `demo/` screenshots. No build step, no server.

## Settings to fill in
Near the bottom of `index.html`:
- `CHECKOUT_URL`: the Stripe Payment Link for the Buy buttons
- `DEMO_EMAIL`: where "Request a live demo" bookings are emailed

Demo times (Mon to Sat, 8am, 10am, 1pm, 5pm, 9pm Central, at least 24 hours out) are set by `HOURS` in the same script.

## Replit
- Import: Create App > Import from GitHub > reid110/heritage-sales
- Run: serves the page on port 5000 for preview
- Deploy: Static, public directory `/` (already set in `.replit`)
- Domain: Deploy settings > Link a domain > get.heritageproject.us, then add the A and TXT records Replit shows in Namecheap (host `get`). Leave the `@` and `www` records alone; they run the family site.

## Updating
Changes are pushed to GitHub `main`. In Replit: Git > Pull, then Publish.

Screenshots in `demo/` come from the live family site and show only ancestors who have died.
