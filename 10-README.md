# Coaching Institute Website — Demo

**Live site: https://akash991833.github.io/coaching-institute-website-demo/**

A complete one-page website for a coaching institute, built to be shown to a class owner on a phone. Sample institute ("Merit Point Classes"), sample fees, sample results. No real business is represented.

![Mobile](screenshot-mobile.png)
![Desktop](screenshot-desktop.png)

## What is in it

- **Hero** with the batch range, a free-demo-class button and a small results chart.
- **Courses grid** of 6 batches. Every batch has its own **"Ask about this batch"** WhatsApp button that opens a chat with the batch name already written in the message.
- **Why-us strip**: small batches, weekly tests with marks on WhatsApp, printed notes.
- **Batch schedule** table: on desktop it is a table, on a phone each batch becomes its own card so nothing is cut off.
- **Parent reviews** (marked as sample).
- **Visit section**: Google Maps embed (no API key needed), office hours, phone number, call and WhatsApp buttons, "Open in Google Maps" link.
- **Mobile bottom bar** with Call and WhatsApp.
- **Demo strip** at the top so nobody mistakes it for a live institute.

## Design

- Pure white background, navy text, one accent colour (deep green), no gold, no stock photos.
- Course icons and the results chart are inline SVG, so there are no image files to load.
- Mobile first: tested at 390 px (phone), 768 px (tablet) and 1280 px (desktop).
- Single file, no framework, no external CSS or JS.

## How to change the content

Everything is in `index.html`:

- Courses and fees: the `courses` array in the script at the bottom.
- Results chart: the `years` array next to it.
- Batch schedule: the `<table>` in the Timings section.
- Institute name, address, timings, phone: search for `Merit Point Classes` and `919918331262`.
- WhatsApp number: change `PHONE` at the top of the script (country code, no `+`).

## Stack

Plain HTML, CSS and JavaScript. No build step. Hosted free on GitHub Pages.

## Demo note

This is a sales demo, not a live institute site. The name, fees, results, reviews and address are placeholders and are replaced with the client's own details on delivery.
