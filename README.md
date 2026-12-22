# SkillCraft Vocational Institute

Website **#24 of the 100 Websites Challenge** — a complete, professional
website for a vocational training institute in Lahore, Pakistan.

Built by **Abdullah Mahmood**.

## What it is

A six-page vocational institute website for **SkillCraft Vocational
Institute**:

- **Home** (`index.html`) — hero with your own workstation in every class,
  verified certificates and three batch times, why SkillCraft, popular
  programs, certificate banner, testimonials
- **Programs** (`programs.html`) — 8 hands-on skills programs with a filter
  by category (All / Electrical / Construction / Mechanical /
  Fashion & Beauty / Technology): Electrician & Home Wiring
  (Rs. 6,500/month, 6 months), Plumbing & Pipe Fitting
  (Rs. 5,500/month, 4 months), Welding & Fabrication
  (Rs. 6,000/month, 5 months), Carpentry & Woodwork
  (Rs. 5,000/month, 4 months), Tailoring & Fashion Design
  (Rs. 5,500/month, 6 months), Mobile Phone Repair
  (Rs. 7,000/month, 3 months), AC & Refrigeration Technician
  (Rs. 7,500/month, 4 months), Beautician & Salon Skills
  (Rs. 6,000/month, 3 months) — plus a certificates section with a
  verification checker (try SC-2026-1042)
- **Workshops** (`workshops.html`) — weekend one-day workshops (Home Wiring
  Safety, TIG Welding Basics, Solar Panel Installation, Sewing Machine
  Repair, Mobile Screen Replacement, Furniture Polishing & Finishing,
  Rs. 2,000–3,500), three batches (Morning 9:00–11:00 AM, Afternoon
  3:00–5:00 PM, Evening 6:00–8:00 PM), weekly timetable for all 8 programs,
  weekly tests every Saturday, new batches monthly
- **Enrollment** (`enrollment.html`) — three clear steps: pick program &
  batch, choose payment plan (monthly or full program — 10% off), then
  confirm. The total fee updates live; a confirmed enrollment gets a
  reference like `SC-XXXXXX` and a one-tap WhatsApp confirmation
- **About** (`about.html`) — Ustad Muhammad Rafique (Electrical & Solar),
  Miss Fatima Noor (Tailoring & Fashion Design), Sir Ahmed Raza
  (Welding & Plumbing), Sir Bilal Hussain (Mobile Repair & AC Technician);
  fee plans — Monthly, Full Program (save 10%), Family (second member
  saves 15%); testimonials (4.9★ from 700+ students) and FAQs
- **Contact** (`contact.html`) — 2nd Floor, Main Boulevard, Johar Town,
  Lahore. Mon–Thu & Sat 9:00 AM – 8:00 PM, Fri 9:00 AM – 1:00 PM and
  3:00 PM – 8:00 PM, Sun closed. Phone 0300 234 5678,
  email admissions@skillcraft.pk, message form

## Details

- **Theme:** teal/amber trades theme, responsive layout, light + dark
  colour schemes (single shared `assets/css/style.css`)
- **Behaviour:** single shared `assets/js/script.js` — mobile menu, program
  filter, certificate checker, enrollment form with live fee estimate +
  reference + WhatsApp link, contact form, FAQ accordion, today's-hours
  highlight, and a time-aware "Institute Open Now / Closed" badge driven
  by the institute's own hours (Mon–Thu & Sat 9:00 AM – 8:00 PM,
  Fri 9:00 AM – 1:00 PM & 3:00 – 8:00 PM, Sun closed)
- **Photos:** 8 real workshop photos under `assets/img/` (electrical,
  welding, tailoring, carpentry, mobile repair, plumbing, vocational
  training)
- **Note:** institute name, instructor names, program fees, workshop fees,
  phone number, email and address are placeholders created for the
  100 Websites Challenge — confirm them with the institute before use.

## Run locally

```sh
python3 -m http.server 8324
```

Then open <http://localhost:8324/>.
