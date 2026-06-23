# Office Kult Studio — Founding Member Site

A private wellness club founding-member landing page. Candlelit members'-club look, wellness-led, with a tasting-style membership card, a founding-seat seal, and a working waitlist.

One self-contained file: `index.html`. No build step, no dependencies. Deploys to Vercel as-is.

## Four things to swap (all flagged in `index.html`)

1. **Brand name** — set to `Office Kult Studio`. Search it to change.
2. **City** — set to `San Francisco`. Search it to change.
3. **Waitlist** — set `FORMSPREE_ENDPOINT` near the bottom of `index.html` to collect emails (free at [formspree.io](https://formspree.io), one line). Leave it blank to preview — the form still shows the "seat is held" confirmation.
4. **Seat counter** — set `SEATS_TOTAL` / `SEATS_CLAIMED`; bump `SEATS_CLAIMED` as founders sign on and the "remaining" number updates.

## Membership tiers (from the wellness model)

| Tier  | Price     | What it is |
|-------|-----------|------------|
| Space | $150 / mo | Wellness space access (sauna, plunge, recovery) |
| Plus  | $250 / mo | + booking priority, bring a guest |
| Keys  | $375 / mo | + community, city & fine-dining access, the app |

Founding members hold the founding rate (20% under list) for as long as they keep the seat. If you change pricing in the model, change it here too so they match.

## Deploy

- **Vercel CLI:** run `vercel` from this folder, then `vercel --prod`.
- **Drag & drop:** drop this folder onto [vercel.com/new](https://vercel.com/new).
- **Git:** push this folder to a repo and import it on Vercel; it auto-deploys on every push.

## Notes

- Intentionally copy-and-type-driven, no photos. Real imagery of the space (sauna / plunge / recovery) will lift it another level — image slots are easy to add when you have shots.
