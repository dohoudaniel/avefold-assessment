# AveFold Software Engineer Assignment: Profile Card

A responsive personal profile card built with OpenAI Codex for the AveFold Software Engineer practical assignment.

- **Live page:** https://dohoudaniel.github.io/avefold-assessment/
- **Codex chat (prompts and replies):** https://chatgpt.com/s/cx_6b2696668db481919791592b9d76f32a
- **Prompts used:** [PROMPTS.md](PROMPTS.md)

## What it includes

- Name, professional role and three technical skills
- A light/dark mode toggle that follows the system setting, remembers your choice and applies it before the page paints
- A two-column layout on desktop that restacks into one column on mobile (tested from 320px to 1366px)
- Interactive skills: selecting a skill shows the real project behind it
- A live Lagos local-time clock
- Copy email and a downloadable contact file (.vcf)

## How it was built

All code was generated and revised in OpenAI Codex, in a single `index.html` file with no frameworks or libraries. Each change was specified in a prompt, tested in the browser, and fixed through Codex.

## How I tested it

- Both themes, including after a reload
- Each skill and its project link
- Copy email and Save contact
- Keyboard-only navigation
- JavaScript disabled (the skills still display)
- Widths of 1366px, 800px, 375px and 320px

## Run it locally

Download `index.html` and open it in any modern browser.
