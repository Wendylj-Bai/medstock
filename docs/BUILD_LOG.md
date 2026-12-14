# Build log

How MedStock was built, in order: what I added, what broke and what I changed because of it. The
newest entry is at the bottom. For what the app does today, see the [README](../README.md). For
the formulas, see [How It Works](HOW_IT_WORKS.md).

Each entry has three parts:
- **Built:** what changed
- **Problem:** what went wrong or what I learned, if anything
- **Decision:** what I chose and why

---

## 1. Formulas from the course

**Date:** November 1, 2026

**Built:** The calculation engine in `inventory_math.py`: EOQ, total cost, safety stock and reorder
point under uncertain demand and lead time, the loss function, fill rate, the newsvendor model and
ABC classification. I used the professor's notation so the code reads like the slides.

**Decision:** Every formula test uses a worked example from the course deck as its expected value.
If a test fails, the code is wrong, not the example. This is still the rule in `AGENTS.md`.

## 2. A fictional hospital and its stock

**Date:** November 1, 2026

**Built:** A synthetic US hospital with 30 supplies from four made-up vendors, stored in SQLite.
Stock is kept as lots with lot numbers and expiry dates and issued earliest-expiry first (FEFO).
Every movement writes a ledger row that is never deleted.

**Problem:** Hospital supplies expire. An order quantity that looks cheapest by EOQ can leave stock
on the shelf past its expiry date.

**Decision:** Order quantities are capped by shelf life, and the Expiry tab projects which lots
will expire before they can be used. I also added VED criticality (Vital, Essential, Desirable) so
a ventilator circuit gets a higher service level than a box of gauze. Neither of these came from
the course.

## 3. Forecasting

**Date:** November 1, 2026

**Built:** Moving average, exponential smoothing, Holt and Winters from the forecasting unit. The
app backtests all four on each item's history and uses the one that would have been most accurate.

**Problem:** When an item runs out, recorded usage drops, and the forecast learns that demand fell.
It then orders less, which causes more stockouts.

**Decision:** Unmet demand is recorded as usage, so the forecast sees what the wards asked for, not
only what they got.

## 4. Purchasing and the simulation clock

**Date:** November 1, 2026

**Built:** One purchase order per vendor, built from the reorder plan and approved by the user.
Simulated vendors acknowledge, ship, sometimes run late and sometimes send less than ordered. The
flow is modeled on the EDI messages real hospitals use (850 order, 855 acknowledgement, 856 ship
notice). A simulation clock moves the hospital forward day by day so I can see whether the reorder
decisions hold up.

**Problem:** At first, reloading the page could change what a vendor did with an order.

**Decision:** Each order's story (delays, short shipments) is decided once, when the order is sent,
from a random generator seeded by the order number. The clock then reveals it day by day.

## 5. A data loss, and a guard against it

**Date:** November 1, 2026

**Problem:** Two AI assistants were editing the project at the same time, and a test run opened my
real database and wiped my simulated history.

**Decision:** `conftest.py` now makes any test that tries to open the real database fail. Every
test runs on a temporary copy. The first working rule in `AGENTS.md` is "one assistant at a time",
and the second is to back up the database before risky work.

## 6. Sign-in and the public homepage

**Date:** November 1, 2026

**Built:** A public homepage that explains the project, and an invite-only demo behind a sign-in.
Passwords are stored only as salted PBKDF2 hashes in a secrets file that is never committed.

**Decision:** Credentials are shared privately and never written in the code or the docs.

## 7. Two bugs found by using the app

**Date:** November 1, 2026

**Problem 1:** The dashboard filters didn't seem to do anything. The first fix made them strict,
but filtering for "OK" still didn't bring OK items to the top. The real cause was that two columns
both showed "🟢 OK", and the one being filtered was the second column, so the table looked
unchanged.

**Decision:** Reorder status became the first column, the availability label became "Enough stock",
and I added a Sort by option. Lesson: a filter can work correctly and still look broken.

**Problem 2:** After approving one vendor's draft order, the Purchasing screen stayed on that vendor
instead of moving to the next draft.

**Decision:** Drafts are listed first, and after an order is approved or deleted the screen opens
the next draft. Both bugs now have tests.

## 8. Recalls, vendor outages and KPIs

**Date:** November 1, 2026

**Built:** I wanted to see what happens when things go wrong in the supply chain.
- **Recalls:** a recalled lot is pulled from the shelf, the app lists which wards already received
  it, and any delivery with that lot number is refused at the dock.
- **Vendor outages:** orders sent to a vendor during an outage are rejected, and new orders go to
  each item's backup vendor at a 12% higher price.
- **KPIs:** fill rate, stockouts, inventory turns, days on hand, waste and vendor on-time delivery,
  with weekly trends.
- **Random events:** the simulation can trigger recalls and outages on its own.

**Decision:** A recall is a loss, not demand, so it doesn't inflate the forecast. The backup vendor
is used only during an outage, which shows the cost of supply risk without complicating normal
ordering.

## 9. Going live

**Date:** November 1, 2026

**Built:** Published the code to a public GitHub repo and deployed it on Streamlit Community
Cloud. Every push to `main` updates the live app.

**Decision:** The secrets file and databases are excluded from git, and commits use GitHub's
private noreply email. The live demo starts from fresh sample data, not my own history.

**Known limit:** All visitors share one database on the live app, and it resets when the app
restarts.

## 10. Writing and documentation

**Date:** November 1 and 2, 2026

**Built:** I rewrote the homepage and README in plain, first-person language. I took out long
dashes, arrows and phrasing that sounds machine-written, and fixed plurals such as "1 items". I
added a clear split between what came from the course and what I added. I also added `AGENTS.md`,
a guide so any collaborator or AI assistant can pick up the project, and this build log.

**Decision:** MedStock isn't finished. The roadmap is in the README and in `AGENTS.md`, and each
new feature gets an entry here.

## 11. A new look

**Date:** November 2 and 3, 2026

**Built:** I mocked up a cleaner design first, then rebuilt the app to match it.
- **Logo and colors:** a new logo (a supply box with a medical cross) and a violet theme with
  red, amber, green and blue accents.
- **Navigation:** the 12 pages moved from tabs to a menu in the sidebar, with the simulation clock
  under it. Only the open page is drawn, which also makes the app faster.
- **Icons:** my own icon set in place of emojis, with a colored tile for each page and KPI card.
- **KPI page:** a clearer text hierarchy, with section headers that say which question each group
  of numbers answers.
- **Homepage:** rebuilt in a corporate style, with a workflow diagram of a simulated day.

**Problem:** Drawing only the open page meant one page could no longer borrow a name set up by
another. I also named the menu function `go`, which overwrote the chart library and broke three
pages.

**Decision:** I added a test that opens every page from the menu, so a page that depends on
another page fails right away.

## 12. One delivery, several lots

**Date:** November 3, 2026

**Built:** A delivery line can now arrive as two or three lots from different production runs,
each with its own expiry date. About 3 in 10 shipped lines are split this way. The vendor's ship
notice lists every lot, receiving puts each lot on the shelf separately, and the manual receive
form has a lots table where you can add or change rows.

**Problem:** Two things could have gone quietly wrong. Receiving three lots as three separate
deliveries would have counted three lead-time samples for one truck and skewed σL. And a recall
of the second lot in a delivery would have been missed, because the old check only looked at the
first lot.

**Decision:** A multi-lot receipt is one delivery with one ledger row, and every lot is checked
before anything is saved. Recalls now check every lot on the way and refuse only the recalled
one. The split uses its own random numbers, so it does not change any vendor's dates or
quantities, and a test proves that.

## 13. From 30 to 150 items

**Date:** November 3, 2026

**Built:** The sample catalog grew from 30 to 150 items in six categories: medicines, IV fluids,
consumables, laboratory, and two new ones, surgical and respiratory supplies. Generic names only,
the same four fictional vendors, three years of daily usage for every item.

**Decision:** The new items were added after the original 30 in the generator. The generator uses
a fixed random seed and draws numbers in list order, so the original 30 items kept exactly the
same history, row for row, and every existing test stayed valid. I checked that by comparing the
old and new files. The homepage now counts the items from the catalog instead of saying "30".

## 14. A more visual dashboard

**Date:** November 4, 2026

**Built:** The dashboard now reads at a glance. The KPI cards show fill rate and inventory value
with a trend line for the last 8 weeks. Below them sit a demand chart (8 weeks of actual demand
plus a 4-week forecast), a reorder status donut, vendor on-time bars and an ABC-VED grid. The
alerts that used to stack up as colored message boxes are now one card, each with an Open button
that jumps to the right page. The Vital items at risk became a sorted table instead of one long
sentence.

**Problem:** With 150 items, the old Vital items message was a paragraph nobody could scan, and
trend lines need weeks of simulated history before they mean anything.

**Decision:** Charts only use data the app already records. When there is no history yet, a card
shows the number without a trend instead of an invented line.

## 15. A calmer dashboard and a shorter menu

**Date:** November 4, 2026

**Built:** The dashboard became a summary: four equal KPI cards, a table of the 8 most urgent items
with the draft-order action right under it, three supply-alert cards with a status label and an
action, and four charts in two even rows. The full 150-item table, its filters and the measured
fill rate moved to a new Inventory page. The sidebar shows six main pages, puts the rest under
"More", and folds the simulation clock and policy settings into "Planning settings".

**Problem:** The page had grown long, card heights did not match, and at tablet width the
four-column rows squeezed labels down to one letter.

**Decision:** Rows of cards wrap (4 across on a desktop, 2 x 2 on a tablet) instead of squeezing.
Risk is always written out in words, not shown by color alone. The calculations did not change:
the four KPI values were checked before and after and match.

## 16. Ask MedStock, the first AI feature

**Date:** November 3, 2026

**Built:** An AI assistant page. You ask a question in plain English and it answers with
MedStock's own numbers. It works through seven read-only tools that wrap functions the app already
had (the reorder plan, item detail, KPIs, supply risks, purchase orders, lot trace and an item
search). Every answer shows what it looked up, how long it took and what it cost, and all of that
goes into an audit log. I also wrote a design document for the later AI phases (docs/AI_DESIGN.md).

**Problem:** Language models can state numbers confidently that are not in the data, and an
assistant with write access to a stock system is risky.

**Decision:** The model does no inventory math and has no tool that changes anything. After each
answer the app compares every figure with the tool results and flags any that did not come from
the data. There is a daily dollar limit per user, checked before each question, and a limit on lookups per question, and text from
vendor notes or recalls is treated as data, never as instructions. The tests use a scripted fake
model, so they are free and run offline.

## 17. Audit fixes: safer actions and consistent pages

**Date:** November 4, 2026

**Built:** I ran a full product audit of the live demo and worked through it page by page.
- **Confirmations:** recalls, vendor disruptions, random events, write-offs (one lot or all expired
  lots), approving a purchase order, deleting a draft, cancelling an order and unusually large issues
  now open a confirmation first. It lists exactly what will change, says whether it is a simulated
  event, and nothing is saved until I press Confirm.
- **Inventory:** search, quick views with counts (Order now, Shortage risk, Incoming, Expiring), one
  status per item written as a word, optional calculation columns, row actions and a full CSV export.
  The measured fill rate moved to Reports.
- **Other pages:** Forecast starts with the items that are rising, Alerts separates active events,
  recalls, disruptions and history, Reports explains metrics that cannot be calculated yet, Item
  detail shows the operational numbers first and keeps the formulas under Calculations, and the
  Calculators check their inputs and can reset to the slide example.
- **Help:** a new Help page with statuses, workflows, formulas and how to reset the demo. The open
  page is now in the address bar, so a reload returns to the same page after signing in.

**Problem:** The audit said Help signed people out. It did not: Help works from the menu. Any reload
starts a new browser session, and sign-in lives only in the session, so the audit tool landed on the
sign-in screen. While checking, I also found two older bugs. The shelf-life warning fired for almost
every order because rounding the order quantity looked like a cap. And Purchasing crashed when the
clock moved past a draft's need-by date.

**Decision:** A confirmation stores one pending action with an id and removes it before running it,
so a Streamlit rerun or a double click can never apply it twice. Random events are chosen first and
applied after Confirm, using the same random draws as before, so seeded simulations do not change. I
compared every page's numbers before and after on the same data: the calculations did not change.

## 18. Last two confirmations and a notification bell

**Date:** November 4, 2026

**Built:** Ending a vendor disruption early and refusing a delivery line at the dock now open a
confirmation too, so every action that cannot be undone asks first. The disruption confirmation shows
the vendor, the current disruption and how many items moved to a backup vendor. The dock confirmation
shows the order and line, the item, the quantity refused and the vendor. I also added a notification
bell at the top of the sidebar. It counts recalled lots from the last 14 days, vendors disrupted
today, and items with stock that has expired or expires within 30 days, each record once. It opens
Alerts, and the red number only appears when something is active.

**Problem:** The Alerts menu item already had its own red number, counting something slightly
different. Two numbers side by side that disagree are worse than one.

**Decision:** The bell is the only count; the Alerts menu item no longer has a badge. The counting
rules live in one small function (events.alert_counts) with its own tests: zero, one, several
categories, no double counting and "99+". Tests also check that opening a confirmation, Cancel and a
repeated request change nothing, that Confirm applies once, and that only one badge is drawn. The
test tool cannot press Esc or the dialog's X, so I checked those in a real browser on a sandbox copy
of the data: both closed the dialog without changing anything, and Confirm refused the line exactly
once. Full suite: 136 tests pass.

## 19. Ask MedStock on Gemini

**Date:** November 4, 2026

**Built:** Ask MedStock now runs on Google Gemini by default (`gemini-3.5-flash-lite`, through the
official `google-genai` SDK), with Anthropic Claude kept as an option. A small provider adapter turns
each company's request and reply format into one shared shape, so the seven read-only tools, the
agent loop, the audit log, the usage caps and the grounding check did not change. Each audit row now
records the provider and model. The page shows a privacy note above the chat.

**Problem:** Gemini's free tier has no per-answer charge, and the app cannot tell whether a key belongs
to a free-tier or a billed project, so a cost of "free" could not be trusted for the dollar limit. The free
tier may also use what people type to improve Google's products. And the Streamlit test runner reads the
local secrets file, which holds a real key, so a test could have called the real API.

**Decision:** Every Gemini answer is priced at Google's standard paid rates and labelled as an estimate,
not an invoice; the daily dollar limit counts that estimate, even when the app is set to the free tier.
The limit is checked before each new question, so the answer in progress can take the day's total
slightly over it; it is a guardrail, not an exact hard cap.
With the free setting, the page adds that the expected charge is $0 within the free tier and that
MedStock has not verified the billing status. Every provider also has a daily question limit. Only
MedStock's tools are offered: no Google Search, so answers can only use the fictional data, and the docs
say the free tier must never see real hospital, patient, vendor-confidential or personal information.
`conftest.py` blocks AI client creation in every test, both the app's own factories and the Google and
Anthropic SDK constructors; the tests use scripted fake replies for text answers, several tool rounds,
bad and malformed tool calls, refusals, errors (with key-like text redacted from the log), round limits,
budgets and missing keys. I checked the model once by hand with my own key on a throwaway copy of the
sandbox data: it looked up the reorder plan and answered with its numbers.

**Correction:** My first pricing charged cached input tokens twice. Gemini's `prompt_token_count`
already includes the cached tokens, so they were billed at the normal input rate and again as cache
reads, and the cache rate was wrong ($0.30 instead of $0.03). Now cached tokens are taken out of normal
input and priced once at $0.03 per million. A test with 6,000 cached tokens out of 10,000 checks the
exact amount ($0.00263).

## 20. Introducing Ask MedStock

**Date:** November 4, 2026

**Built:** Ask MedStock now has a place on the homepage, a slim card on the Dashboard and its own tab
in Help. The homepage section explains what you can ask, shows four example questions and has one
button: "Open Ask MedStock" when you are signed in, "Sign in to try Ask MedStock" when you are not
(signing in then lands on Ask MedStock). The Ask MedStock page now starts with what it is for; the
privacy note, provider and model, read-only limits, audit log and cost estimate wording stay. The Help
tab lists the seven read-only lookups, what it cannot do, privacy and usage limits. Ask MedStock also
moved out of "More" into the main menu, after Reports.

**Problem:** "AI agent" invites people to assume it can act. It cannot: it reads data and answers.

**Decision:** Every page and document calls it a Gemini-powered, tool-using, read-only assistant and
says it cannot place orders, change stock, resolve alerts or carry out its suggestions. Approval-based
features are labelled "Coming later". Tests check the wording (including that "autonomous" never
appears), the signed-in and signed-out homepage buttons, the Dashboard shortcut and the Help tab.

## 21. Cards that open the list behind them

**Date:** November 5, 2026

**Built:** The Dashboard's **Order now** card opens Inventory with the Order now quick view selected
and the other filters cleared, so the rows match the card's count. The Purchasing **Drafts** card
filters the Purchase orders list to drafts only, shows an active state while the filter is on, and
offers **All open orders** to remove it. Neither opens a draft or writes anything. Each card is one
real button covering the card, so it works with a mouse, Tab and Enter, and screen readers hear the
count ("View 75 items to order now"). The five Purchasing stage cards now wrap on narrow screens
instead of squeezing into five columns.

**Problem:** The numbers on the cards were a dead end: seeing "Order now: 75" meant finding the same
list again by hand, and the Purchasing cards were cut off on a tablet with the menu open.

**Decision:** Each card sets the page's existing filter (the Inventory quick view, a drafts filter on
the order list), and the address carries it as `?view=`, so a reload returns to the same view after
sign-in. The count and the rows come from the same data. The remaining Purchasing cards and an
ordering step from Inventory are left for the next packet.

## 22. Every Purchasing card is a filter

**Date:** November 5, 2026

**Built:** The With vendor, In transit, At the dock and Late cards now filter the Purchase orders list
the same way Drafts does. One table in app.py (`PO_FILTERS`) holds each card's rule, labels and address
slug, and both the card count and the filtered list come from it, so they cannot disagree. One card
is active at a time; clicking it again or pressing **All open orders** clears it. A card with 0 shows
an empty list, not all orders, and no order opens until you choose one. Jumping straight to an order
that the active card does not include turns the filter off.

**Problem:** The stage cards showed numbers but led nowhere. A late order also needed to show up
where people expect it: "Late" is about the promised date, not a separate stage.

**Decision:** Late keeps MedStock's existing rule (sent, confirmed or shipped and past the promised
date), so it overlaps With vendor and In transit on purpose; the tests check that overlap. The
active card's ring no longer changes its size, so all five cards stay the same height.

## 23. Drafting orders from Inventory > Order now

**Date:** November 5, 2026

**Built:** The Inventory page's **Order now** view now has the same **Prepare N draft purchase
orders, one per vendor** button as the Dashboard. It drafts every eligible Order now item, skips
items already in a draft, and lands on **Purchasing > Drafts** with the first new draft open. It
never approves or sends anything.

**Problem:** Inventory > Order now showed exactly the items to order, but the only way to order them
was a link back to the Dashboard. The shortcut was missing where the list actually is.

**Decision:** I moved the Dashboard's suggestion math into one shared helper, so both pages show the
same vendors, items and value and call the same draft step. I also made that draft step one database
transaction: the check for items already in a draft and the new drafts are saved together, so a
double click or the same button pressed in a second tab adds nothing the second time. In the browser
I double-clicked the button on a throwaway copy of the data: it made exactly one set of drafts, with
no item drafted twice and nothing sent. The full suite passed with 189 tests.

## 24. The bell goes where the alert is handled

**Date:** November 5, 2026

**Built:** The notification bell now opens the page where its alerts are handled. When only stock is
expiring, it opens **Inventory > Expiring**; recalls, vendor disruptions or a mix open **Alerts**, and
Alerts then shows the expiring-stock count with a button to Inventory > Expiring. Its screen-reader
label is now "Open notifications, N active" with the exact number; the red badge still stops at 99+, and
the tooltip still gives the count for each kind.

**Problem:** The bell always opened Alerts, but most of its count is usually expiring stock, which
Alerts does not list. Clicking a red "6" led to a page that showed none of the six.

**Decision:** The bell's expiry count and the Inventory "Expiring" quick view now share one rule
(`events.expiring_item_ids`), so the bell's number is the number on the list it opens; before, each
had its own copy of the rule, which could drift apart. The destination is decided from the same counts the bell shows,
and opening it is navigation only. Tests cover nothing active, each category alone, a mix and 99+, the
address, matching counts and an unchanged database fingerprint.

## 25. Scenario comparison engine (slice 1)

**Date:** November 8, 2026

**Built:** `scenarios.py` runs the same simulated period under two policies and compares them. Policy A
is Vital 99%, Essential 95%, Desirable 90%; policy B changes the Vital level only. Both runs start from
a frozen copy of the sample data, built in memory (the clock starts November 1, 2026), and run 7 to 60
days with random recalls and outages off. `kpis.py` gained separate money measures: recorded write-offs
and recalls, stock that expired during the period but is still on the shelf, usable and total book
inventory at the end, purchases received at the PO price, orders not yet received, and freight. There
is no page yet.

**Problem:** Each vendor order's story is seeded by its PO number. Two policies number their orders
differently, so in a test run 52 of 57 PO numbers pointed to different orders, and the two policies got
different lead times, backorders and expiry dates. The live database was also a poor starting point: it
is shared, changes, and its draft orders silently stop the simulation from reordering those items.

**Decision:** Scenario runs use keyed vendor draws (`purchasing.PairedVendorDraws`): lead time is keyed by vendor and sent date, backorders, expiry and lots by vendor, item and sent date.
Normal use is unchanged. I recorded a golden run of the old vendor code first, then moved its draws
behind `OrderNumberDraws`, and the golden run still matches exactly. Every comparison checks itself:
same requests, and identical vendor outcomes wherever both policies ordered alike, or the differences
are withheld. The engine reports differences, and for several runs their mean, range and direction; it
never names a preferred policy. In one 60-day run, policy B had fewer Vital stockouts than A, which is
exactly why one run proves nothing. One 60-day pair takes about 41 seconds on my laptop. The full suite
passed with 237 tests.

## 26. Homepage redesign

**Date:** December 13, 2026

**Built:** Updated `homepage.py` with an interactive 3-tab product preview in the hero (Dashboard, Inventory, Ask AI), color-coded tool cards, an interactive sample answer previewer for Ask MedStock, a mobile navigation menu inside the sticky bar, and a tabbed switcher for the "From the course" and "My additions" cards.

**Problem:** The old homepage had a static hero photo that did not show the signed-in app, five identical purple tool headers, and 13 stacked course and extension cards that made the page very long. Below 1100 px, the header links disappeared with no fallback menu.

**Decision:** I kept all existing section anchors, workflow diagrams, honest AI scope, and test contracts intact while replacing the static hero graphic and stacked card lists with interactive Streamlit segmented controls and pure CSS mobile navigation. All prose follows the plain-language rules in `AGENTS.md`.

---

## 27. Inventory Impact Agent and Case Coordinator

**Date:** December 13, 2026

**Built:** The first specialist agent of the Supply Recovery Team: the deterministic Case Coordinator
(`open_or_get_case` in `assistant.py`, writing to `recovery_cases` and `case_reports`) and the read-only
Inventory Impact Agent (`run_impact_agent`). It adds two read-only tools (`get_ward_usage` and
`get_event_scope`) alongside Ask MedStock's tools so it can identify affected items (sorted by VED and days
of supply), lots, hospital wards and exposed open purchase orders for a vendor outage, lot recall or
shortage-risk item. A deterministic validator checks referenced item IDs, PO numbers and grounded figures
against the engine before displaying the report on **Alerts** (`Recalls & disruptions`). The homepage table
and `docs/agentic_workflow.json` (`static/home/agentic-workflow.html`) now mark the Inventory Impact Agent
as Built while Sourcing Agent and Recovery Planner Agent remain Coming later.

**Problem:** Ask MedStock's seven tools did not expose which hospital wards consume an item or group an
entire vendor outage or recall into one case-ready scope, and running free-form chat had no structured
handoff table for the future Sourcing Agent and Recovery Planner Agent.

**Decision:** Keep Ask MedStock's `TOOLS` and `HANDLERS` untouched at seven lookups, and give the
Inventory Impact Agent `IMPACT_TOOLS` plus a strict JSON report structure saved in `case_reports`. Every
run shares the same provider adapter, daily caps, cost estimates and `ai_runs` audit log, and remains
strictly read-only.
