# Exercises

The work I can't open-source, with screenshots.

The code for these lives in private repos, so there is nothing to clone here. What you get is the question each one started from, how it looks, and the part that was hard. On all of them I was the web developer: frontend and UI/UX design. The longer answers are in [my notebook](https://arundada9000.vercel.app/work).

| | Question | Answer |
| --- | --- | --- |
| 1 | [How do you make sure one chair is never sold twice?](#1-grooma) | Grooma |
| 2 | [Where do you start with a Loksewa syllabus?](#2-yoursarathi) | YourSarathi |
| 3 | [How do you report a disaster when the network is gone?](#3-sajilo-sahayata) | Sajilo Sahayata |
| 4 | [Why is room hunting still a Facebook scroll?](#4-roomeo) | Roomeo |
| 5 | [What should a police office use instead of paper?](#5-nagrik-sahayata-pradali) | Nagrik Sahayata Pradali |
| 6 | [How does one site run a national IT club?](#6-code-for-change-nepal) | Code for Change Nepal |
| 7 | [What is left to rebuild in a puzzle from 1995?](#7-easy-lights-out) | Easy Lights Out |
| 8 | [How do you run a live quiz with no connection in the hall?](#8-sajilo-quiz) | Sajilo Quiz |
| 9 | [What does a minesweeper with a teacher look like?](#9-easy-minesweeper) | Easy Minesweeper |
| 10 | [Can a to-do list understand what you mean?](#10-doto) | DoTo |
| 11 | [Will this business idea lose money?](#11-makesense) | MakeSense |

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

## 3. Sajilo Sahayata

**Q. How do you report a disaster when the network is gone?**

When a hill road goes, the phone tower often goes with it. So a report is written to the phone first, sent when a signal returns, and followed until somebody solves it. No data at all? It can go as an SMS. There is also a rescue whistle, a go-bag list and an earthquake drill you are allowed to fail.

![Sajilo Sahayata landing page, a contour map with a flood report on it](images/sahayata-landing.webp)

<p>
<img src="images/sahayata-report.webp" width="31%" alt="Picking what is happening on the report form">
<img src="images/sahayata-sos.webp" width="31%" alt="Emergency numbers, whistle and SOS light">
<img src="images/sahayata-nepali-night.webp" width="31%" alt="The home screen in Nepali at night">
</p>

**The hard part.** Sending a report exactly once. The page and the service worker both want to empty the queue when the signal comes back, and a dropped connection looks the same whether the report arrived or not. So every report carries its own id, only one of the two may send at a time, and the server ignores an id it already has. A report that gets refused stays on the phone with the reason.

- **My part:** frontend and UI/UX design. It began with a hackathon team of four and won InnovateX
- **Built with:** React, Express, TypeScript, MongoDB, Leaflet, Twilio, Gemini
- **See it:** [open the app](https://deer-hack-sajilo-sahayata.vercel.app) · [full working](https://arundada9000.vercel.app/work/sajilo-sahayata) · [first version's code](https://github.com/arundada9000/Sajilo-Sahayata), which is public

<sub>In a real emergency call first: police 100, fire 101, ambulance 102.</sub>

---

## 4. Roomeo

**Q. Why is room hunting still a Facebook scroll?**

You scroll the groups, call about a room that went last week, and pay a broker to walk you round. Roomeo draws the city as a street instead. The number plate on a building is the rent, a lit window means the room is still free, and you don't submit an inquiry. You knock.

![Roomeo home page, a brick house whose windows are real rooms](images/roomeo-street.webp)

<p>
<img src="images/roomeo-phone-map.webp" width="31%" alt="Rent plates on a map of Kathmandu">
<img src="images/roomeo-visit.webp" width="31%" alt="Planning a visit">
<img src="images/roomeo-offline.webp" width="31%" alt="The offline page, a candle and the words batti gayo">
</p>

<sub>Test listings. The anime characters have moved out.</sub>

**The hard part.** "Near campus" is a distance, and pins on a map don't know distance. PostGIS does. Rooms within 2 km come back in one query.

- **My part:** frontend and UI/UX design, on my own project
- **Built with:** Next.js, TypeScript, PostgreSQL with PostGIS, Prisma, Leaflet
- **See it:** not live yet, but here is the [full working](https://arundada9000.vercel.app/work/roomeo)

---

## 5. Nagrik Sahayata Pradali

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

## 6. Code for Change Nepal

**Q. How does one site run a national IT club?**

Events, certificates, donations, careers and a resume builder behind one login. They used to live in separate tools, and none of them knew who a student was.

![Certificate verification page](images/cfc-certificate.webp)

![Events page with filters](images/cfc-events.webp)

**The hard part.** Deciding who can do what. It has 7 roles and 50+ permissions, with exceptions per person, over 22 API modules. You sign in with a passkey, and anyone can check a certificate from its QR code.

- **My part:** frontend and UI/UX design, with the Sajilo Digital team
- **Built with:** React, TypeScript, Express, MongoDB, WebAuthn
- **See it:** [codeforchangenepal.com](https://codeforchangenepal.com) · [full working](https://arundada9000.vercel.app/work/code-for-change-nepal)

---

## 7. Easy Lights Out

**Q. What is left to rebuild in a puzzle from 1995?**

The board is an apartment block at night. Every light is a window with somebody still awake, tapping one flips its neighbours too, and you are the caretaker. Seven modes, a street of forty houses, and a cat called Batti who gives hints.

![Easy Lights Out home page, a building under the moon](images/lights-out-home.webp)

![The Street, a row of houses to put to bed](images/lights-out-street.webp)

**The hard part.** Some boards can't be solved, and nothing about them looks wrong. Lights Out is secretly algebra where 1 + 1 = 0, so the game solves each board as a set of equations before you see it. An ordinary 5x5 board that has an answer has four of them, so it finds them all and keeps the shortest.

- **My part:** frontend and UI/UX design, on my own project
- **Built with:** Next.js, TypeScript, Zustand, Motion, Web Audio
- **See it:** [play](https://easylightsout.vercel.app) · [the solver](https://easylightsout.vercel.app/solver) · [full working](https://arundada9000.vercel.app/work/easy-lights-out)

---

## 8. Sajilo Quiz

**Q. How do you run a live quiz with no connection in the hall?**

The whole quiz night runs from one laptop. Teams call a number, you open the card, somebody buzzes, you give the points. After the first visit it never asks for the internet again.

![The question board, thirty number cards on a green cloth](images/quiz-board.webp)

<p>
<img src="images/quiz-buzzers.webp" width="48%" alt="Four buzzers, blue was first">
<img src="images/quiz-cue.webp" width="48%" alt="The host's screen with the answer on it">
</p>

**The hard part.** The hall must see the question and must not see the answer, and there is no server to keep two screens in step. So the projector and the host get a window each, and the windows talk to each other inside the browser. The board owns the truth. The host's screen only asks.

- **My part:** frontend and UI/UX design, on my own project
- **Built with:** React, TypeScript, Vite, hand-written CSS
- **See it:** [open the app](https://sajiloquiz.vercel.app) · [full working](https://arundada9000.vercel.app/work/sajilo-quiz)

---

## 9. Easy Minesweeper

**Q. What does a minesweeper with a teacher look like?**

The mines are asleep under a quilt. Wake one, and the game goes back to the moment before your click and tells you whether there was a safe move sitting right there. There usually was.

![Easy Minesweeper home page](images/minesweeper-home.webp)

<p>
<img src="images/minesweeper-board.webp" width="68%" alt="A No Guess board halfway through">
<img src="images/minesweeper-loss.webp" width="24%" alt="The game explaining that the click had an 87% chance of a mine">
</p>

**The hard part.** Being fair. No Guess boards are dealt again and again until the solver can finish one from the first click. It uses only what a player can see, and it never trusts your flags, because a flag is only what you believe.

- **My part:** frontend and UI/UX design, on my own project
- **Built with:** Next.js, TypeScript, Zustand, Motion, Web Audio
- **See it:** [play](https://easyminesweeper.vercel.app) · [full working](https://arundada9000.vercel.app/work/easy-minesweeper)

---

## 10. DoTo

**Q. Can a to-do list understand what you mean?**

Type "call mum tomorrow at 6pm" and Dot, who is an orange circle, works out the rest. Tasks, notes, steps and photos in one place, in 18 looks. No account, and no server with a copy.

![DoTo front page, a large orange face with a text field for a mouth](images/doto-dot.webp)

<p>
<img src="images/doto-write.webp" width="31%" alt="Typing a task in plain words">
<img src="images/doto-today.webp" width="31%" alt="Today in the dark">
<img src="images/doto-upcoming.webp" width="31%" alt="Upcoming, with a calendar">
</p>

**The hard part.** Knowing when a word is not a date. The first version saw times in ordinary numbers. Now a word only counts as a date when the words around it say so, and every sentence that fools it becomes a test.

- **My part:** frontend and UI/UX design, on my own project
- **Built with:** Next.js, TypeScript, Dexie, Zustand, Motion
- **See it:** [open the app](https://sajilotodo.vercel.app) · [full working](https://arundada9000.vercel.app/work/doto)

---

## 11. MakeSense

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
| Sajilo Builder | Website for a construction and equipment rental company, in two languages | [Site](https://arun-builder.vercel.app) |
| Kapi portfolio | The notebook itself | [Open it](https://arundada9000.vercel.app) |

---

Want to see the code for one of these, or have a problem worth an exercise? Write to [arunneupane0000@gmail.com](mailto:arunneupane0000@gmail.com).

<sub>© 2026 Arun Neupane. Screenshots belong to their projects.</sub>
