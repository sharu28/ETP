# Escape to Paradise 2027

Landing page for Escape to Paradise (ETP) 2027, the Rotaract Round Trip organised by the Rotaract Club of Colombo.
Live at https://www.escapetoparadiserotaract.com

## How it's built

A single static page with no build step:

- `index.html`: the whole page (HTML, CSS and a small script).
- `img/`: city posts for the itinerary, the licensed Yala photo, and `img/past/` photos from ETP 2018.
- `media/`: Rodrigo's ETP 2018 video testimonial, its poster and English captions.
- `vercel.json`: tells Vercel to serve the files as they are (no framework, no build).

Other photos load from Cloudinary (`res.cloudinary.com/ds4xc6fcf`).

## Price states

The price shown switches by Sri Lanka time: Early Bird until 20 Dec 2026, Regular until 20 Jan 2027, then "Registration closed".
To preview another date, add `?now=2027-01-05T10:00:00Z` to the URL.

## Deploying

The Vercel project `etp` deploys `main` to production. Push or merge to `main` to publish.

The previous React/Vite site is in the history at commit `7dd0f3a`.
