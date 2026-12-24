# BookEase

**A full-stack appointment booking SaaS starter: React, Node, Express, MongoDB and Stripe, in TypeScript.**

[![BookEase](screenshots/cover.png)](https://bookease-booking-demo.vercel.app)

**[Live demo](https://bookease-booking-demo.vercel.app)** · **[Get the source on Gumroad](https://saadshabbir4.gumroad.com/l/bookease)**

BookEase gives salons, clinics, consultants and tutors a branded booking page, a staff calendar, deposits and reminders. The live demo runs entirely in your browser with sample data: click **Try the demo** to open the owner dashboard, or **Book a demo appointment** to see what customers see.

## What customers get

- A mobile-first booking page: service, staff (or "any available"), date and time, details
- Real available slots that respect working hours, existing bookings, buffers, time off, minimum notice and the business timezone, including DST changes
- A confirmation email with a calendar invite, and an automatic reminder
- Self-service reschedule and cancel through a secure link
- Optional Stripe Checkout for a deposit or the full price

## What the business owner gets

- A dashboard with revenue, bookings and no-show rate
- A day and week calendar with one column per staff member
- Services, staff, working hours, time off and customers
- Branding, timezone and booking rules in Settings
- Light and dark mode

## For developers

- TypeScript on both sides, with a typed API
- 60 automated tests: slot engine unit tests, API tests against an in-memory MongoDB, and Playwright end-to-end tests
- Runs with one command and no setup: `npm run dev:memory` (no MongoDB, Stripe keys or email account needed)
- A static demo build (`npm run build:demo`) you can host anywhere and send to clients
- Docker files, `.env.example` files and a full README

## Screenshots

![Owner dashboard](screenshots/screenshot-1-dashboard.png)
![Staff calendar](screenshots/screenshot-2-calendar.png)
![Public booking page](screenshots/screenshot-4-public-booking.png)
![Mobile](screenshots/screenshot-5-mobile.png)

## Get it

The source is sold on Gumroad under a commercial license: **[BookEase on Gumroad](https://saadshabbir4.gumroad.com/l/bookease)**. This repository is the showcase; it does not contain the source.

## Need a booking system built for your business or client?

I'm Saad Shabbir. I build MERN apps and test automation for startups and product teams. I can re-brand BookEase, connect it to your payments and email, and deploy it.

- Services and contact: https://saadshabbir-sdet.vercel.app
- LinkedIn: https://www.linkedin.com/in/saad-shabbir-6312a0159
- More products: https://saadshabbir4.gumroad.com
