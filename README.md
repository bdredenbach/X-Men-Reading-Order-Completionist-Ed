<p align="center">
  <img src="assets/readme-banner.png" alt="The Ultimate X-Men Reading Order — Completionist Edition" width="100%">
</p>

<p align="center">
  <strong>A fan-made, completionist reading-order checklist for X-Men and Marvel's mutant universe.</strong>
</p>

<p align="center">
  <a href="#license"><img src="https://img.shields.io/badge/License-MIT-blue.svg" alt="MIT License"></a>
  <a href="#features"><img src="https://img.shields.io/badge/PWA-Ready-brightgreen.svg" alt="PWA Ready"></a>
  <a href="#continuity-scope--audit"><img src="https://img.shields.io/badge/Continuity-Earth--616-red.svg" alt="Earth 616"></a>
  <a href="#continuity-scope--audit"><img src="https://img.shields.io/badge/Checkpoint-December%202026-purple.svg" alt="Current Checkpoint"></a>
</p>

<p align="center">
  <a href="#overview">Overview</a>
  ·
  <a href="#features">Features</a>
  ·
  <a href="#continuity-scope--audit">Scope</a>
  ·
  <a href="#quick-start">Quick Start</a>
  ·
  <a href="#license">License</a>
</p>

---

<p align="center">
  <a href="https://bdredenbach.github.io/X-Men-Reading-Order-Completionist-Ed/">
    <img src="https://img.shields.io/badge/🚀%20OPEN%20THE%20READING%20ORDER-Visit%20the%20App-red?style=for-the-badge" alt="Open the X-Men Reading Order App">
  </a>
</p>

---


## 📖 Overview

**The Ultimate X-Men Reading Order** is a browser-based, offline-ready checklist application built for readers who want to experience the X-Men's Earth-616 history as completely as practical.

Rather than focusing solely on an "essential reading" list, the **Completionist Edition** follows the broader mutant timeline — including major series, teams, crossovers, guest appearances, annuals, specials, and continuity-relevant side stories.

From the original **1963 X-Men** through the modern era, the goal is simple:

> **Follow the mutant timeline. Track your journey. Leave no important story behind.**

> [!NOTE]
> **Progress Units**
>
> The tracker uses **checklist entries** as its progress units. Some entries represent multiple individual issues when those issues form a single reading sequence or crossover block.
>
> Therefore, the checklist-entry count should **not** be interpreted as the total number of individual comic issues represented. The current data contains **5,470+ explicitly numbered issue references**, plus collected-edition/OGN rows whose underlying issues are not individually enumerated; this is intentionally shown as an issue-reference floor rather than a false exact unique-issue total.

---

## ⚡ Features

| | Feature | Description |
|---|---|---|
| 📚 | **21 Chronological Volumes** | Follow the mutant timeline through major publishing eras. |
| 🎯 | **596 Checklist Entries** | A broad completionist reading order covering mainline, side, and crossover material. |
| 🔀 | **Interleaved Crossovers** | Follow complicated events in a practical reading sequence. |
| 🏷️ | **Context-Aware Labels** | Quickly identify main reading, optional material, guest appearances, specials, and other categories. |
| 💾 | **Local Progress Tracking** | Mark entries as read and keep your progress automatically in your browser. |
| ▶️ | **Continue Reading** | Jump straight to the next unread core entry, with optional material as a fallback. |
| 📦 | **Progress Backup & Restore** | Export your reading progress to a small JSON file and restore it on another browser or device. |
| 🏁 | **Volume Controls** | Mark core reading or an entire volume complete, and undo either choice when curiosity strikes. |
| 📱 | **Installable PWA** | Install the app on desktop or mobile like a native application. |
| 📴 | **Offline Capable** | Once cached, the reading tracker can continue working without an internet connection. |
| 🔒 | **Privacy First** | No account, registration, analytics tracking, or backend required. |

---

## 🧬 Continuity Scope & Audit

| Metric | Details |
| :--- | :--- |
| **Universe** | Earth-616 |
| **Time Period** | 1963 – Present |
| **Volumes** | 21 chronological volumes |
| **Checklist Entries** | 596 sequence units |
| **Publication Checkpoint** | December 10, 2026 |

**Audit checkpoint:** December 10, 2026. Publications covered through December 9, 2026. Verified additions: *Fugitive X-Force* #1 as a new post-DNX Earth-616 core entry; *X-Men* (2024) #42 as the direct DNX aftermath; *Gambit Gone* #4; and *Wade Wilson: Deadpool* #11. *Black Cat* (2025) #16–17 was added as optional mutant-adjacent companion reading after the December 9 issue made the Emma Frost/X-Men arc explicit; #16 is a catch-up from its verified November 11 publication. *Gambit Gone* remains clearly separated as an Earth-295/Earth-616 companion. *Marvel Winter Break Special 2026* #1 remains excluded until its December 30 on-sale date. No reprints, duplicate printings, or future issues were added. **596 checklist entries; 5,470+ explicitly numbered issue references.** Splash artwork is synchronized to the 596-entry count.

### Progress & Data Safety

- Reading progress stays local to the browser/device; there is no account or server sync.
- **Back Up Progress** exports a JSON file containing completed checklist IDs.
- **Restore Progress** replaces the current local progress with a validated backup and ignores entries that no longer exist in the current edition.
- **Continue Reading** jumps to the first unread core entry, or the first unread optional entry when all core reading is complete.
- **Volume completion** distinguishes the core reading path from optional material.
- Volume completion controls are reversible: completed core/all-reading buttons can be used to uncheck that scope again.

### What's Included

- **Jump-in / jump-out crossover rule:** when an event moves between titles, chapters stay interleaved in narrative reading order rather than being grouped by series.

- **X-Men** and **Uncanny X-Men** primary runs
- Major mutant team titles
  - *New Mutants*
  - *X-Factor*
  - *X-Force*
  - *Excalibur*
  - *Generation X*
  - and other major mutant teams
- Major crossover events
- Annuals and specials
- Anthology and continuity-relevant stories
- Important X-Men appearances outside their primary titles
- Significant *Avengers*, *Fantastic Four*, and other guest appearances
- Expanded Silver Age material
- *Hidden Years* era material
- Modern-era mutant titles
- Current-era material through the December 2026 publication checkpoint

> [!IMPORTANT]
> **Completionist does not mean "every comic Marvel has ever published featuring a mutant."**
>
> The goal is a practical, continuity-focused Earth-616 reading experience that captures the major X-Men story, supporting books, meaningful guest appearances, crossovers, and continuity-relevant material without turning the tracker into an unmanageable catalog of every incidental cameo.

> [!TIP]
> **Debatable Placements**
>
> X-Men continuity has decades of retcons, flashbacks, publication-order conflicts, and stories that overlap multiple eras.
>
> Where a placement is debatable, the application provides contextual information rather than pretending there is always one universally accepted answer.

---

## 🚀 Quick Start

The application is built entirely with client-side web technologies.

### Option A — Use the Live App

Once GitHub Pages is enabled, simply open the published site in your browser.

### Option B — Download the Repository

Clone the repository:

```bash
git clone https://github.com/bdredenbach/X-Men-Reading-Order-Completionist-Ed.git

## 🤝 Acknowledgments

**The Ultimate X-Men Reading Order** was built by **Brad Redenbach**, with AI-assisted development and troubleshooting support from **ChatGPT**.

The project remains fan-made and independent.

