# Exercises

The work I can't open-source, with screenshots.

The code for these lives in private repos, so there is nothing to clone here. What you get is the question each one started from, how it looks, and the part that was hard. On all of them I was the web developer: frontend and UI/UX design. The longer answers are in [my notebook](https://arundada9000.vercel.app/work).

| | Question | Answer |
| --- | --- | --- |
| 1 | [How do you make sure one chair is never sold twice?](#1-grooma) | Grooma |
| 2 | [Where do you start with a Loksewa syllabus?](#2-yoursarathi) | YourSarathi |
| 3 | [What should a police office use instead of paper?](#3-nagrik-sahayata-pradali) | Nagrik Sahayata Pradali |
| 4 | [How does one site run a national IT club?](#4-code-for-change-nepal) | Code for Change Nepal |
| 5 | [Why is room hunting still a Facebook scroll?](#5-roomeo) | Roomeo |
| 6 | [Will this business idea lose money?](#6-makesense) | MakeSense |

There are [more at the bottom](#more-exercises).

---

## 1. Grooma

**Q. How do you make sure one chair is never sold twice?**

Booking and shop software for barbers in Nepal. Customers book without an account. Owners run the day from one dashboard: chairs, walk-ins, staff hours, commission.

![Grooma dashboard with a live lane for each barber](images/grooma-dashboard.webp)

<p>
<img src="images/grooma-calendar.webp" width="70%" alt="Grooma calendar with one column per chair">
<img src="images/grooma-phone-nepali.webp" width="26%" alt="Booking a haircut on a phone in Nepali">
</p>

**The hard part.** Two phones can both see 10:30 free, and both press Book. Hiding taken times in the browser doesn't stop that. Checking again on the server doesn't fully stop it either. So the last word goes to Postgres:

```sql
ALTER TABLE appointments
  ADD CONSTRAINT appointments_no_double_booking
  EXCLUDE USING gist (
    barber_id WITH =,
    tstzrange(start_time, end_time) WITH &&
  )
  WHERE (status IN ('PENDING', 'CONFIRMED'));
```

There are 700+ automated tests, and one of them races for a chair.

- **My part:** co-founder, frontend and UI/UX design
- **Team:** [Bibek Bhusal](https://github.com/bibek-bhusal03) and me
- **Built with:** Next.js, TypeScript, PostgreSQL, Drizzle, Better Auth, Playwright
- **See it:** [groomabooking.online](https://groomabooking.online) · [try the demo](https://groomabooking.online/demo) · [full working](https://arundada9000.vercel.app/work/grooma)

<sub>The screens show a demo shop. The names are made up.</sub>

---

## 2. YourSarathi

**Q. Where do you start with a Loksewa syllabus?**

Also known as Loksewa Sarathi. One app for each exam, instead of one app that is vaguely about all of them. Even Arjun needed a sarathi.

![YourSarathi home page](images/yoursarathi.webp)

The first one out is License Sarathi, for the secondary teaching licence. Timed mocks are marked the way the real paper is, and every question you miss comes back until you get it right twice in a row. It works with no connection.

![License Sarathi home page](images/license-sarathi.webp)

- **My part:** co-founder, frontend and UI/UX design
- **Team:** [Bibek Bhusal](https://github.com/bibek-bhusal03) and me
- **Built with:** Next.js, TypeScript, PostgreSQL, Drizzle
- **See it:** [yoursarathi.app](https://yoursarathi.app) · [license.yoursarathi.app](https://license.yoursarathi.app)
- **Coming soon:** Nasu, Kharidar, Adhikrit, Operator and Banking

---

## 3. Nagrik Sahayata Pradali

**Q. What should a police office use instead of paper?**

A case system for Area Police Office Butwal. Before it, the register was the whole system. Finding an old case meant a morning of flipping pages, and access was whoever was holding the book.

No screenshots of this one, for obvious reasons. Here is the shape of it:

```mermaid
flowchart LR
  A[Officer desk<br>own cases only] --> C[Next.js app<br>role checks]
  B[Station chief<br>whole station] --> C
  C --> D[(PostgreSQL)]
```

**The hard part.** Getting to roles. The first try was a spreadsheet where nobody could agree on the columns. The second was a shared app where anyone could delete anything. The third checks who you are before it shows you a case, and that one stayed.

- **My part:** frontend and UI/UX design, with the Sajilo Digital team
- **Built with:** Next.js, PostgreSQL, Prisma, Docker, on a server inside the office
- **See it:** you can't, but there is a [full working](https://arundada9000.vercel.app/work/nagrik-sahayata-pradali)

---

## 4. Code for Change Nepal

**Q. How does one site run a national IT club?**

Events, certificates, donations, careers and a resume builder behind one login. They used to live in separate tools, and none of them knew who a student was.

![Certificate verification page](images/cfc-certificate.webp)

![Events page with filters](images/cfc-events.webp)

**The hard part.** Deciding who can do what. It has 7 roles and 50+ permissions, with exceptions per person, over 22 API modules. You sign in with a passkey, and anyone can check a certificate from its QR code.

- **My part:** frontend and UI/UX design, with the Sajilo Digital team
- **Built with:** React, TypeScript, Express, MongoDB, WebAuthn
- **See it:** [codeforchangenepal.com](https://codeforchangenepal.com) · [full working](https://arundada9000.vercel.app/work/code-for-change-nepal)

---

## 5. Roomeo

**Q. Why is room hunting still a Facebook scroll?**

Rooms get advertised in Facebook groups with grainy photos and "DM for price". Half are gone by the time you find them. Roomeo puts them on a map you can search.

<p>
<img src="images/roomeo-map.webp" width="31%" alt="Room prices on a map of Kathmandu">
<img src="images/roomeo-room.webp" width="31%" alt="Details page for a room">
<img src="images/roomeo-saved.webp" width="31%" alt="Saved places">
</p>

<sub>Test listings. No, the rooms don't come with anime characters.</sub>

**The hard part.** "Near campus" is a distance, and pins on a map don't know distance. PostGIS does. Rooms within 2 km come back in one query.

- **My part:** frontend and UI/UX design, on my own project
- **Built with:** Next.js, TypeScript, PostgreSQL with PostGIS, Prisma, Leaflet
- **See it:** not live yet, but here is the [full working](https://arundada9000.vercel.app/work/roomeo)

---

## 6. MakeSense

**Q. Will this business idea lose money?**

Put in your prices, costs and customers. It works out profit, break-even, runway and tax, then shows what happens if you were too optimistic. Nothing leaves your device.

![Cash flow for a sample business](images/makesense-cashflow.webp)

**The hard part.** Making the numbers agree with each other. My first version was a pile of calculators that contradicted themselves. The second used normal JavaScript numbers and the cents went missing. Now there is one model that every screen reads from, and decimal arithmetic all the way through.

- **My part:** frontend and UI/UX design, on my own project
- **Built with:** Next.js, TypeScript, Zustand, Dexie, decimal.js
- **See it:** [makesensebusiness.vercel.app](https://makesensebusiness.vercel.app) · [full working](https://arundada9000.vercel.app/work/makesense)

---

## More exercises

Also private, shorter answers.

| Project | What it does | See it |
| --- | --- | --- |
| Sajilo Digital | Company site you drive by typing in a terminal | [Site](https://sajilodigital.com.np) · [working](https://arundada9000.vercel.app/work/sajilo-digital) |
| School management system | Admissions, fees, attendance, exams, payroll and parent portals in one place | Private |
| Loksewa Tayaari | Computer Operator exam practice that works offline | [App](https://loksewa-tayaari.vercel.app) · [working](https://arundada9000.vercel.app/work/loksewa-tayaari) |
| ProjectShelf | Finds and opens your projects when you have too many of them. I have too many of them | [App](https://sideprojectshelf.vercel.app) · [working](https://arundada9000.vercel.app/work/project-shelf) |
| Sajilo Quiz | Runs a live quiz on a big screen, no internet needed | [App](https://sajiloquiz.vercel.app) · [working](https://arundada9000.vercel.app/work/sajilo-quiz) |
| Sajilo Builder | Website for a construction and equipment rental company, in two languages | [Site](https://arun-builder.vercel.app) |
| Easy Minesweeper | Minesweeper with hints that explain themselves | [Play](https://easyminesweeper.vercel.app) |
| Easy Lights Out | Six ways to turn all the lights off | [Play](https://easylightsout.vercel.app) |
| Kapi portfolio | The notebook itself | [Open it](https://arundada9000.vercel.app) |

---

Want to see the code for one of these, or have a problem worth an exercise? Write to [arunneupane0000@gmail.com](mailto:arunneupane0000@gmail.com).

<sub>© 2026 Arun Neupane. Screenshots belong to their projects.</sub>
