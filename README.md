# SACDC Institute management system

A management system for a placement-training academy in Tiruchirappalli. The office runs admissions, batches, attendance, fees and certificates from it, and students use the portal and the Android app for their own attendance and fees.

Public site and portal: https://sacdc-academy.vercel.app/

## What it handles

- Admission enquiries and registration from the public site
- Batches, courses and student records
- Attendance, marked live by staff
- Fees: due dates with countdowns, part payments, receipts
- Certificates and reports, with Excel export
- Student portal: own attendance, fees and materials
- Android app with offline mode: attendance and fee entries save on the phone and sync when the connection returns

## How it is built

React and TypeScript on the front end, Node and Express on the API, Prisma for the data layer, Postgres on Neon. Hosted on Vercel and Git-connected, so a push to main deploys. Web and Android share one backend.

See ARCHITECTURE.md for how the pieces fit.

## Screenshots

| Public site | Courses |
| --- | --- |
| ![Public site](sacdc-home.png) | ![Courses](sacdc-courses.png) |

## Not in this repo

The application code, the client's data, the database and every login stay private. Nothing here is a copy of client data. The screenshots show public pages only.
