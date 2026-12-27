# BeatBook

Order book for an FMCG distributor, run from the salesman phone.

**Live:** https://beatbook-alpha.vercel.app/

![BeatBook](screenshot.png)

## What it does

- Beat-wise shop list with the salesman own beat and an all-shops view
- New order in a few taps: pick shop, pick products, quantity
- Order book and a per-day summary, salesman-wise and product-wise
- Share the day summary on WhatsApp
- Works without internet; demo data loads on first run and clears in one tap

## Run

Open `index.html` in a browser. Nothing to install.

## Deploy

It is a static folder, so any static host works. On Vercel:

```
vercel --prod
```

## Data

- All data is in `localStorage` on the device. Two phones do not see each other data.

## Keys

- No keys, no accounts.

## License

No license file is included yet. Ask the owner before you redistribute it.
