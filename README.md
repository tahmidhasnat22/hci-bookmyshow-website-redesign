# BookMyShow Website Redesign: Human Computer Interaction (HCI)

A user-centred redesign of the BookMyShow event-booking website, covering user research, usability goals, parallel design, peer review, card sorting, a style guide, a 25-frame Figma prototype and a formative evaluation. The project focuses on two problems found in user research: a confusing event page, and unclear payment and transaction feedback.

> **Project type:** Group assignment (team of four), module **CT026-3-2-HCI Human Computer Interaction**, Asia Pacific University of Technology & Innovation (APU), Malaysia, BSc (Hons) Computer Science (Cyber Security), August 2026.
> **Disclaimer:** This is an academic concept project. It is not affiliated with or endorsed by BookMyShow, and no real booking or payment is performed. The prototype is front-end only.

![Design process](design-process.png)

---

## 1. My contribution

The team split the report into four stages. I owned **Stage 3: Design and Prototype** and the **website design** (the Figma prototype).

| Area | What I did |
|---|---|
| **Stage 3 (full chapter)** | Parallel design, comparison of the four designs, peer-to-peer evaluation, combined design, participatory card sorting, style guide and the final prototype with its design rationale |
| **Parallel design** | Drew my own set of sketches (home page, event page with zone selection, checkout and payment) and mapped every element to a Stage 2 strategy |
| **Card sorting** | Planned and ran the closed card sort on UXtweak with 10 participants and turned the results into an information architecture |
| **Prototype** | Built the clickable Figma prototype (25 desktop frames) |
| **Project planning** | Shared task, with the other three members |

The other stages were done by teammates and are summarised below so this page describes the whole project: Stage 1 (user, task and environment analysis), Stage 2 (usability goals and competitive analysis) and Stage 4 (formative evaluation).

---

## 2. The problem (Stage 1 and Stage 2)

Research with BookMyShow users (survey, observation and review of complaints) found two groups of problems:

| Area | Evidence from the survey |
|---|---|
| **Information and visual hierarchy** | 96.7% were unsure which information mattered most (Q6); 90% found colour and layout unclear (Q7); 53.3% could not tell seating zones apart (Q8); 82.1% were not told about auto-assigned seats (Q10) |
| **Checkout burden** | 76.7% said checkout asks for too much (Q11); 100% had to re-type their details (Q12); 56.7% struggled with form fields (Q13) |
| **Payment feedback** | 100% were unsure if the payment worked (Q14); 46.7% paid again (Q15) |

Stage 2 turned this into three usability goals, each with design strategies:

| Goal | Strategies |
|---|---|
| **Error** (main goal) | R1 visibility of system status, R2 error prevention, R3 help users recognise, diagnose and recover from errors, R4 Postel's Law |
| **Efficiency** | S1 aesthetic and minimalist design, S2 user control and freedom, S3 match with the real world |
| **Memorability** | L1 visual hierarchy, L2 consistency and standards, L3 affordances and signifiers |

---

# Stage 3: Design and prototype (my part)

## 3. Parallel design

Four team members each sketched the same two screens, alone and without colour, against the same "must include" brief. The two screens were chosen because the survey showed the event page was the biggest problem.

| Screen | Must include (examples) |
|---|---|
| **Event page with ticket zones** | Header with search, location, language, Help/FAQ; title, date, time and venue grouped; venue map with legend; sold-out zones labelled; "Auto-Assigned Seating" or "Select Your Seat" badge on every zone; tickets left; quantity selector; one price with fee breakdown; refund note; one main button |
| **Checkout and payment** | Four-step progress indicator; order summary with "Change"; short form; "Use Saved Profile Info"; inline validation; card, online banking and e-wallet; "you are being redirected, do not refresh" notice; Processing, Success and Failed states with next steps |

My own sketches (Design 1), with every element tied to a Stage 2 strategy:

| Home page | Event page and zones | Checkout and payment |
|---|---|---|
| ![Sketch: home](sketch-home.jpg) | ![Sketch: event page](sketch-event-page.jpg) | ![Sketch: checkout](sketch-checkout.jpg) |

**What worked in my design:** event facts next to the poster, a line-up with an "Information" button, a venue map with the stage and entry blocks, shaded unavailable zones, a plus/minus quantity stepper, an order summary with a "Change" button, a "save profile" toggle and separate Success and Failed boxes.
**What it missed against the brief:** seating badges, zone descriptions, tickets left, a fee breakdown, refund information, conditional ID field, inline errors and a bank-redirect notice. I recorded these gaps honestly so the combined design could fill them.

Comparing all four designs against the same checklist showed that Design 4 covered almost every item but was very dense, while Designs 1 to 3 each had ideas Design 4 lacked (performer line-up, policy placed above the main button, refund box beside the zone list, "Change" link). So **no single design was enough**.

## 4. Peer-to-peer evaluation

Three students who did not create the designs scored each one on the lecturer's 13-aspect template (layout, navigation, colour, typography, feedback, accessibility, form design, error handling and more), 1 to 5 per aspect, out of 65.

| Design | Average score (out of 65) |
|---|---|
| Design 1 | 52.3 |
| Design 2 | 52.7 |
| Design 3 | 45.7 |
| Design 4 | 54.3 |

![Peer review scores](peer-review-scores.png)

Key findings: the map next to the zone list worked best; Help/FAQ belongs in the header, not the footer; each zone's colour must match on the map, legend and card; the seating badge is mandatory on every zone; the ID field should appear only when needed; and Failed messages must say what to do next. The team chose **Option B, merging the best ideas** rather than picking one design.

| Idea in the combined design | Taken from | Strategy |
|---|---|---|
| Event details beside the poster with a breadcrumb | Designs 1 and 2 | L1 |
| Help/FAQ and a category bar in every header | Designs 2 and 4 | L2 |
| Coloured venue map, legend and aligned zone list | Designs 1 and 4 | L3 |
| Seating badge on every zone | Designs 2 and 4 | R2 |
| Sold-out status and tickets left | Design 4 | R2 |
| One price with fees, refund line, one main button | Designs 1, 2 and 4 | L1, S1 |
| Order summary with "Change", progress steps, save-profile switch | Design 1 | S2, R1 |
| Seats-held timer, ID only if required, inline validation | Designs 3 and 4 | R2, R4 |
| Processing, Success and Failed with next steps | Designs 1 and 4 | R1, R3 |

The combined design was redrawn on paper, then cleaned up in Figma with the missing bank-redirect notice, tickets-left counts and zone descriptions added:

![Combined blueprint](combined-blueprint.jpg)

## 5. Participatory design: card sorting

**Why:** the survey showed users could not tell which information on the event page mattered (Q6, Q7), so I used card sorting to let users set the priorities.

| Decision | Choice |
|---|---|
| Type | Closed card sort with three groups: High (seen at once), Medium (one scroll or click), Low (footer, tab or subpage) |
| Tool | UXtweak, unmoderated |
| Participants | 10 completed (11 started; the incomplete one was not counted), all in Malaysia and all previous online ticket buyers |
| Cards | 15, such as event title, venue map, zone prices, tickets left, seating badge, fee breakdown, refund policy, Help/FAQ, add to calendar |
| Timing | Median 1 min 22 s (fastest 46 s, slowest 2 min 14 s) |

| Set-up | Participant view | Results matrix |
|---|---|---|
| ![Card sort set-up](cardsort-setup.jpg) | ![Participant view](cardsort-participant.jpg) | ![Results matrix](cardsort-results-matrix.jpg) |

![Card sort results](card-sort-results.png)

**What the results showed:**

- The cards needed to choose and buy a ticket (date, time and venue, zone prices, tickets left, Select Tickets, refund policy) were put in High by 60%.
- The seating badge had the strongest agreement (70% Medium): people want it when they look at a zone, not before.
- Add to calendar was the only card most people (60%) put in Low, so it moved to the confirmation page.
- Agreement was moderate, with two ties: fee breakdown (50% High, 50% Medium) and Help/FAQ (40% High, 40% Low). I handled the ties with solutions that suit both groups: a one-line fee breakdown under the main price, and a small always-visible Help link that opens a full help page.

![Information architecture](information-architecture.jpg)

## 6. Style guide

The style guide keeps every screen consistent (strategy L2). Values come straight from the Figma file.

![Palette](style-guide-palette.png)

| Area | Rule |
|---|---|
| **Theme** | Dark theme to match BookMyShow's own look and make posters and the venue map stand out; a light theme is available through a header switch |
| **Colour rules** | Red only for the one primary action on each screen; each zone keeps the same colour on map, legend, card and ticket summary; colour is never the only clue (sold-out zones also say "SOLD OUT") |
| **Typography** | One family, Poppins; hierarchy from size and weight (H1 48 px, H2 28 px, body 14 to 16 px, total price 24 px bold) |
| **Buttons** | Primary red button, 12 px radius, at most one per screen and greyed out until the user can proceed; secondary buttons are outlined; text links for Cancel and Change |
| **Components** | Zone card (radio, colour dot, name, price, description, seat icon, tickets left), seating badge pill, form field with green "Looks good" and red error states, four-step progress bar, payment status box, info and warning notices |
| **Icons and tone** | One thin outline icon style, always with a text label; short friendly messages such as "Looks good" and "Please don't refresh or close this page" |
| **Accessibility check** | WCAG 2.1 contrast: main text 15.0:1 and secondary text 5.9:1 pass; two weak spots were recorded for Stage 4 (button text at 4.2:1, and white labels on CAT 2 and CAT 3 map blocks) |

Reference screens (sign-in layout, help centre, payment success, seating blueprint, zone-to-checkout flow and the existing BookMyShow look) were collected as a mood board before building:

![Mood board](mood-board.jpg)

## 7. Final prototype (Figma)

The clickable prototype has **25 desktop frames (1280 px)** in three groups: the **booking flow** (home, event page, zone selected, seat pop-up, checkout, inline errors and bank notice, redirecting, processing, success, failed and e-ticket), **category pages** (concerts, live shows, fan meets, festivals, comedy, sports) and **account and help** (sign in, create account, my bookings, help FAQ and a light-theme concept). A small "Demo only: Success / Failed" switch next to the Pay button lets testers choose the payment result to see.

| | |
|---|---|
| ![Home](proto-01-home.jpg) | ![Category page](proto-02-category.jpg) |
| **Home and global navigation:** same header on every page, Help always visible | **Category page** with quick filters |
| ![Sign in](proto-03-signin.jpg) | ![Create account](proto-04-create-account.jpg) |
| **Sign in** with social login | **Create account** with live validation |
| ![Event page](proto-05-event-page.jpg) | ![Zone selection](proto-06-zone-selection.jpg) |
| **Event detail** with seating rule notice | **Zone selection** with tickets left and sold-out zones |
| ![Zone selected](proto-07-zone-selected.jpg) | ![Seat modal](proto-08-seat-modal.jpg) |
| **Quantity and transparent price summary** (maximum 6 tickets) | **Seat selection pop-up**, only for "Select Your Seat" zones |
| ![Checkout](proto-09-checkout.jpg) | ![Inline errors](proto-10-inline-errors.jpg) |
| **Checkout**: three fields, saved profile, payment methods | **Inline validation** next to each field |
| ![Success](proto-11-payment-success.jpg) | ![Failed](proto-12-payment-failed.jpg) |
| **Payment successful** with booking reference | **Payment failed** with retry and other-method options |
| ![E-ticket](proto-13-e-ticket.jpg) | |
| **Booking confirmation and e-ticket** with add to calendar | |

**Design rationale:** the prototype follows one idea, *the user should not have to guess*. Users had to guess what the page was about, which zone they were buying and whether payment had worked, and each design decision removes one guess:

| Goal | How the prototype delivers it |
|---|---|
| **Memorability** | The same header on all pages with Help/FAQ as a button; red used for one main button per page; zone colours repeated on map, legend, card and summary |
| **Error prevention and recovery** | Seating rules on the event page and zone card; sold-out zones faded and unselectable; quantity limited to 6; main buttons grey until the user can proceed; inline fixes while typing; a do-not-refresh notice; then Redirecting, Confirming, Success or Failed with a next step |
| **Efficiency** | Three form fields only, ID only when an event requires it, a saved-profile switch, one price shown once and a "Change" link in the order summary |

---

## 8. Formative evaluation results (Stage 4, by a teammate)

The redesign was evaluated with the DECIDE framework, usability testing and a heuristic review. According to the report's conclusion:

- Participants correctly identified all three payment states.
- Frequent bookers completed checkout with only three inputs.
- Satisfaction rose from **2.07 to 4.3 out of 5**.
- Both methods found the same three main issues: the recovery option on the Failed screen is barely noticeable, the seating badge is easily overlooked, and CAT 2 and CAT 3 are too similar in colour. Seven further issues included contrast, error wording and missing help links.

These results come from a small student study and are not a substitute for testing with real BookMyShow customers.

## 9. Skills practised

`User research (survey, observation)` · `Usability goals and design principles (Nielsen heuristics, Postel's Law)` · `Parallel design and sketching` · `Peer review and design critique` · `Card sorting (UXtweak)` · `Information architecture and visual hierarchy` · `Style guides and design systems` · `Accessibility (WCAG 2.1 contrast)` · `Figma prototyping` · `Usability evaluation (DECIDE)` · `Teamwork and technical writing`

## 10. References

Nielsen, J. and Faber, J. (1996) on parallel design; Spencer, D. (2009) *Card Sorting*; World Wide Web Consortium (W3C, 2018) *Web Content Accessibility Guidelines (WCAG) 2.1*; Figma (n.d.) *Figma design tool*; plus the sources listed in the full report.

---

*Educational group project from a university module. BookMyShow is used as a case study; the redesign is a student concept and is not an official product.*
