# Product

<!-- impeccable:product-schema 1 -->

## Platform

web

## Users
Primary: Office of Industry Partnerships (OIP) staff at HTU. Department coordinators (Computing & Informatics, Engineering Technology, Built Environment Technology) each track the students in their own department; the OIP manager sees all three. They use it daily to see where every student stands, record company answers, assign opportunities and chase what is late. Layout priorities follow this group: dense, scannable, fast to act on.

Secondary: HTU students looking for, or doing, an apprenticeship. They check their applications, deadlines and updates, often on a phone, and apply to open opportunities. Their screens stay simple.

Tertiary: company supervisors, who only see a single weekly-report form for one placed student, through a private link with no login.

## Product Purpose
Replace the spreadsheets, email and WhatsApp the OIP uses today with one place that shows every student's applications and offers, and enforces the OIP's rules automatically. Success: students know where they stand, offers do not sit unanswered, and the OIP sees what needs attention today.

## Positioning
Built around HTU's actual apprenticeship rules and the OIP's own workflow (department coordinators, rejection-priority queue, 3 open applications, 7-day decision window, weekly company reports), rather than a generic job board or ATS.

## Operating Context
Used at a desk by OIP staff during the working day, alongside email, phone calls to companies and existing spreadsheets; students use it on phones and laptops. Companies receive the weekly report link by email or WhatsApp. The OIP separately uses Qualify Crew to match offers to student CVs; CV matching is out of scope here.

## Capabilities and Constraints
- Single-file static HTML/CSS/JS prototype (index.html + guide.html), hosted on GitHub Pages; no backend, demo data saved only in the browser.
- Rules: up to 3 open applications per student (including OIP-assigned ones), a new round only when all are closed; companies reply within 14 days, OIP reminds, then closes for no reply; 7 days to decide on an offer with reminders 2 days before and on the last day; accepting one offer releases the rest; all applications closed with no offer means the OIP follows up.
- OIP: overview and To do list, student board (Looking, Interviewing, Waiting, On hold, Hired, Rejected) with drag and drop plus a Move to menu, student table, opportunities board and table, company replies, weekly reports, add opportunity, outside placements, OIP notes, CSV export, undo, global search.
- Students: home with next step, interviews, open opportunities with search, apply, per-application notes (readable by coordinators and the OIP), merged Updates and history.
- Demo sign-in with demo accounts, account switching, day advance and reset.
- Terminology: opportunity, application, offer, placed/hired, coordinator, OIP manager, queue, weekly report.

## Brand Commitments
- Name: Track My Place. Keep the current graduation-cap logo.
- Slogans: "Know where you stand" (students) and "From spreadsheets to one source of truth" (OIP).
- Must say it is a prototype with demo data and not an official HTU system.
- Colours: keep Track My Place's own original palette (deep purple #4B2E83 accent, lavender-tinted neutrals, purple logo), chosen by the user over a neutral redesign palette. Do not imitate HTU's official branding.
- Look: the familiar admin layout at Linear's finish level with GitHub-style status icons (chosen by the user).
- Keep the two-row top bar with tabs (coordinators asked for it instead of a sidebar) and the light/dark mode switch.

## Evidence on Hand
User testing of V1 with 4 students and 3 OIP coordinators (ease of use 4.5/5, usefulness 5/5 from coordinators). All companies, students and data in the app are fictional; do not invent testimonials, metrics or partner claims.

## Product Principles
1. Show where each student stands at a glance, then the one next action.
2. The system enforces the rules so staff and students don't have to remember them.
3. Every action is confirmable and undoable; nothing surprising happens silently.
4. Coordinators see only their department; students see only what is theirs.
5. Plain, specific wording over explanation.

## Accessibility & Inclusion
Keyboard-operable throughout (drag and drop always has a Move to menu), visible focus, WCAG AA contrast in light and dark mode, works at phone width.
