# Architecture

## Pieces

- **Public site**: course catalogue, admission enquiry and registration flow, portal login entry, contact and location. Static-first, fast on a phone.
- **Portal**: one React and TypeScript app with role-based routes. Office staff and students see different surfaces of the same system.
- **API**: Node and Express, REST, session based. Every role check is enforced on the server, not in the browser.
- **Data**: Prisma over Postgres on Neon. Schema changes go through migrations kept with the code.
- **Deployment**: Vercel, Git-connected. A push to main deploys the web app and the portal together.
- **Android**: a wrapper app around the same web app, with a local queue for attendance and fee entries so a dropped connection does not lose work. The queue syncs when the device is online.

## Why it is shaped this way

The office works from one screen all day, so the portal is built around the daily jobs: who joined, who is present, whose fee is due, what receipt to print. Offline support exists because the front desk connection drops; it is not a feature added for its own sake.

## What is not here

Source code, database, credentials and all client data. This repository is a case study: what the system does, how it is put together, and what it looks like.
