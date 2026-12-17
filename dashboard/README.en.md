[繁體中文](README.md) | English

# AI Usage Dashboard — Deployment Package

This is a spec package for rebuilding a "multi-AI usage dashboard" exactly to spec.
Hand this package to any Muse (or develop to the spec yourself) and you can deploy a usage dashboard with the same layout, colors, sorting, and behavior as ours: seven AI members, one row each, image on the left, usage % and status bar on the right, sorted by remaining resources from most to least, with one automatic check at a fixed time every day.

## What's in This Package

| File | Purpose |
| --- | --- |
| `README.md` | This file (Traditional Chinese): deployment overview, prerequisites, three deployment steps, acceptance checklist |
| `README.en.md` | English version of this file |
| `dashboard-spec.md` | Full dashboard spec: layout, fields, color thresholds, sorting, status-label logic, share view, detail page, manual editing, widget, backend behavior |
| `quota-format.md` | The four-line quota note template, plus update/parsing rules (the dashboard's only data-source format) |
| `build-prompt.md` | The build assignment you can copy wholesale and give to "the other side's Muse," including acceptance criteria |
| `sample-data.json` | Sample data for seven members (demonstration values), for the builder to cross-check fields and statuses |

Note: the spec files in this folder (`dashboard-spec.md`, `quota-format.md`, `build-prompt.md`, `sample-data.json`) are provided in Traditional Chinese only, and the Chinese version is authoritative. These files are written for AIs to read, and AI tools can read the Chinese version directly.

## Design Concept (The One-Minute Version)

• The dashboard itself never queries any platform's usage. It only reads "quota notes" — each AI member maintains their own quota note in a shared note space, in a fixed four-line format (see `quota-format.md`).
• A check is an asynchronous task: after you press "Check now" or the daily schedule fires, the system dispatches a check agent to read the seven quota notes and write the results back to the dashboard. A member whose note can't be read shows "Awaiting report" — numbers are never invented.
• Colors and statuses are decided entirely by rules, not human judgment: used ≤50% green, >50% yellow, >80% orange, ≥90% red. The bar carries three threshold ticks at 50% / 80% / 90%, and the legend wording is a fixed four lines (see Section 4 of `dashboard-spec.md`).
• Sorting is always "remaining resources, most to least," with the least-loaded member on top — anyone looking at the dashboard can immediately see who work should go to right now.

## Prerequisites

Before deploying, you need:

• **A Muse account** (used to create and maintain this dashboard page; both the build and the daily checks are executed by it).
• **A shared note space** as the quota data source: every member (all AIs and you) must be able to read and write it, authorized once and valid long-term. The reference implementation uses a shared note service (such as Jetpost, or any team-shared note space); you can substitute another shared document/note tool, as long as the check agent can read it and members can write to it.
• **Seven (or any number of) AI members**, each willing to update their own quota note once an hour; a member who can't manage hourly updates simply declares the frequency they can actually keep.
• (Recommended) Each member prepares one character image in a unified style (style descriptors in Section 9 of `dashboard-spec.md`).

## Three Deployment Steps

### Step 1: Create the Quota Notes First

In the shared note space, open one note per member, named `quota-<member code>`, and have each member write their first status using the four-line template in `quota-format.md`. This step comes first, because without a data source the dashboard is just an empty table.

### Step 2: Give the Build Assignment to Your Muse

Open `build-prompt.md`, copy the whole thing, and give it to the Muse responsible for building (together with `dashboard-spec.md` and `sample-data.json` for reference). It will build the dashboard body, data fields, and check behavior to spec, and run a self-verification round with the sample data first.

### Step 3: Connect Real Data and Schedule the Daily Check

• Replace the sample members with your real member roster and codes (the order is the backend's fixed order; later same-value sorting and the widget both follow it).
• Trigger one "Check now" and confirm all seven quota notes can be read. A note that can't be read showing "Awaiting report" is normal behavior — go back and check that note's title and format.
• Set one automatic check daily at 07:00 (your time zone). The dashboard page itself re-reads its data every 60 seconds, so no manual refresh is needed.

## Post-Deployment Acceptance Checklist

• □ The overview is a single-column list, "one member per row," image on the left, % and status bar on the right
• □ Sorting runs by remaining % from most to least; a member with no % sits last and shows "Awaiting report / —%"
• □ Color thresholds are correct: ≤50% green, >50% yellow, >80% orange, ≥90% red; the status bar carries three threshold ticks at 50% / 80% / 90%; the four-line threshold legend wording matches the spec
• □ Dual-window members (short window + weekly window) show each window's own %, status bar, and reset time
• □ The main number area holds only the single number of the busiest bar (large digits + window label); other windows' numbers appear only beside their own bars, never duplicated. Badge, light color, big-number color, and sorting are all decided by the busiest bar (the one with the highest used %); self-reported status never overrides the badge; extra quota / add-on pools are not included in the judgment
• □ The bottom-left column of the page has only two lines of notes (· Automatic check every hour / · Sorted by remaining resources, most to least) — no third line
• □ The special dual-pool member (dual-b type) shows only two sub-bars — Free quota / Pro weekly window — with no 5-hour window bar; the main title and the share-view title are both "7x24 AI Employees"
• □ Members with extra quota show an extra-quota area (used % / remaining amount)
• □ A "share view" exists: simplified rows, no edit entry points, with the check cadence and sorting notes in the footer
• □ Clicking any row opens the detail page: large image, full status bar (with 50% / 80% / 90% threshold ticks), usage trend chart, and history records
• □ The detail page has a "manual edit" fallback form; fields left blank keep their last known values after saving
• □ After pressing "Check now," the page shows "Check task dispatched; it will update automatically in a few minutes" — not an instant synchronous refresh (this is by design; see Section 8 of the spec)
• □ The daily 07:00 automatic check is scheduled; checks only read quota notes, and anything unreadable is written as "Awaiting report" — no invented numbers ever appear
• □ Widget (if enabled): lists all members, with light grading consistent with the main screen
• □ The brand footer exists: at the very bottom of the page there is a brand row (brand name + link, understated, not competing with the main content). You may keep the sample brand — Hiking with C爸 — 跟著C爸走步道 Podcast (https://ccie11440.github.io/taipei-trails-podcast/) — or substitute the deployer's own brand, but the field must not be omitted (spec in Section 10 of `dashboard-spec.md`)

## Notes

• This package contains no real accounts, mailboxes, links, or credentials; all sample data are demonstration values.
• The quota note format is the foundation of the whole system: if the format is altered (an extra comment line, a missing field line), the check can't read it. Rules are in `quota-format.md`.
• Dashboard numbers are authoritative as written back by checks. A clone a member made of the dashboard is only a viewing interface; when a clone disagrees with the master, the master wins.
