# PerfPilot

**Find out why a website is slow, then explain it to the person who owns it.**

PerfPilot runs Google Lighthouse on any page, ranks what is holding it back by the time it costs visitors, and writes every fix in plain English, with steps for the platform the site is built on. Then it turns the result into a report a non-technical client can actually read.

**Live demo:** [perfpilot-eight.vercel.app](https://perfpilot-eight.vercel.app) · [sample audit](https://perfpilot-eight.vercel.app/audit?demo=1) · [sample client report](https://perfpilot-eight.vercel.app/report)

![PerfPilot home page with the load timeline](screenshots/hero.png)

> This repository is a showcase. The source code is kept in a private repository. For a walkthrough or a speed audit of your own site, see [Contact](#contact).

---

## Why I built it

I do speed optimisation for client sites on WordPress, Shopify and Kajabi. Every audit had the same problem: PageSpeed Insights gives a score and a list of 30 warnings written for developers, and the client, who is paying for the work, can't tell which three matter.

PerfPilot is the tool I wanted: one URL in, a ranked list of causes out, each one explained in a sentence the site owner understands, with the exact place to fix it on their platform.

## What it does

**A page load drawn as time, not a score.** The timeline shows the moments a visitor notices: when the server answers, when something first appears, and when the main content arrives. A 5.4 second wait is easier to understand as a long grey bar than as "LCP: 5.4 s".

![Audit results: score, summary and load timeline](screenshots/audit-top.png)

**Fixes ranked by what visitors feel.** Issues are sorted by estimated savings on first content, main content and blocked time, not by how many warnings a tool can produce. Overlapping Lighthouse audits (for example a legacy audit and its Lighthouse 13 "insight" replacement) are merged so the same problem is never listed twice.

**Plain English for 50 Lighthouse audit IDs**, grouped into 19 problems a site owner can recognise, such as *"The main image is found too late"* or *"Text is invisible while fonts load"*. Each comes with why it matters and how to fix it.

**Platform-aware steps.** PerfPilot reads the page's network requests to detect WordPress (and page builders like Elementor, Divi, Oxygen, Bricks, WPBakery and Beaver Builder), Shopify, Kajabi, Webflow, Wix and Squarespace, then adds steps specific to that platform. A Kajabi site gets advice about its Header Code box; a WordPress + Elementor site gets advice about background-image heroes and script managers.

**Real-visitor data.** When Google has Chrome UX Report data for the page (or, failing that, the whole site), PerfPilot shows whether real visitors pass Core Web Vitals alongside the lab test.

**Who does each fix.** Every fix is labelled as a quick settings change, a job for a developer, or a hosting change, so the site owner knows what they can do themselves and what to hand over.

**A client-ready report.** One click turns the audit into a clean, printable report with your logo, your name and a "Book a call" button. Save it as a PDF, or copy a share link: the whole report travels inside the link, so nothing is stored on a server.

<p align="center">
  <img src="screenshots/report.jpg" alt="Printable client report" width="720">
</p>

**Works on a phone.**

<p align="center">
  <img src="screenshots/mobile-home.png" alt="PerfPilot home on a phone" width="260">
  &nbsp;&nbsp;
  <img src="screenshots/mobile.png" alt="Audit results on a phone" width="260">
</p>

## The command-line tool

The same engine runs in the terminal, which is handy for auditing a list of prospects before outreach:

```text
$ perfpilot brightpathcoaching.example --out reports/

  brightpathcoaching.example  phone, WordPress + Elementor  score 38/100
  On a phone, visitors wait 5.4 s to see the main content of brightpathcoaching.example.

  Server response    1.1 s  needs work
  First content      2.9 s  needs work
  Speed Index        6.1 s  poor
  Main content       5.4 s  poor
  Blocked time      690 ms  poor
  Layout shift        0.18  needs work

  1. Styles and scripts hold up the first paint  (about 1.4 s faster)
  2. Images are heavier than they need to be  (about 1.1 s faster, 896 KB lighter)
  3. The page ships JavaScript it does not use  (about 900 ms faster, 311 KB lighter)
  4. The server is slow to respond  (about 650 ms faster)
  5. The main image is found too late  (about 640 ms faster)
     …and 10 more in the full report
```

Each run can be saved as Markdown or JSON.

## How it works

```mermaid
flowchart LR
    A[URL] --> B[PageSpeed Insights API<br/>Lighthouse in Google's cloud]
    B --> C[Parser<br/>metrics, field data, audits]
    C --> D[Platform detection<br/>from network requests]
    C --> E[Knowledge base<br/>plain English + per-platform tips]
    D --> F[Ranked fixes]
    E --> F
    F --> G{Summary}
    G -->|ANTHROPIC_API_KEY set| H[Claude writes it]
    G -->|no key| I[Rule-based summary]
    H --> J[Web app · client report · CLI · Markdown · JSON]
    I --> J
```

- **One engine, two front ends.** All audit logic lives in a framework-free core that both the Next.js app and the CLI import.
- **Lighthouse 12 and 13.** The parser understands both the legacy audit IDs and the newer insight audits.
- **AI is optional.** With an Anthropic API key, Claude writes the client summary from the audit data; without one, a deterministic rule-based summary is used, so the tool never depends on an AI call to work.
- **Offline demo mode.** A recorded-style Lighthouse 13 response for a fictional site runs through the same parser, so the whole interface can be shown without network access.

## Built with

Next.js 16 (App Router, Cache Components) · React 19 · TypeScript · Tailwind CSS 4 · Google PageSpeed Insights API · Chrome UX Report · Anthropic Claude API (optional) · esbuild (CLI bundle)

Typography: Barlow Semi Condensed for numbers and headings, Public Sans for reading.

## Status

Working: web app, branded client report with share links, CLI, Markdown/JSON export, demo mode. Tested live against real WordPress and Shopify sites.
Next: saved audit history, before/after comparisons for a site over time, and batch audits from a CSV of URLs.

## Contact

Built by **Saif Ali**, web developer focused on performance, WordPress and custom tools.

Want a live demo, access to the code, or a speed audit of your site? Email **saifalideveloper10@gmail.com**.

---

<sub>The sample site in the screenshots, brightpathcoaching.example, is fictional; the .example domain is reserved for documentation.</sub>
