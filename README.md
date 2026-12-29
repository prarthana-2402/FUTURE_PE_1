# CopyCraft: AI website copy generator for local businesses

Future Interns, Prompt Engineering, Task 1.

**Live demo:** https://prarthana-2402.github.io/FUTURE_PE_1/

## Business chosen
TODO: name, type, area, and why you chose it. The files in `outputs/` use fictional sample businesses.

## The problem
Small businesses often have no clear website text. CopyCraft turns a few facts into homepage, services and call-to-action copy.

## Features
- Five business types: salon, cafe, clinic, coaching center, agency
- Live preview, copy buttons and Markdown download
- Saves multiple clients in the browser
- No server, sign-up or API key
- Midnight and daylight themes with an ink reveal effect

## Prompt logic
Each prompt has a role, business facts, tone, strict rules and one task.
- Facts only: no invented reviews, prices or results
- Missing facts are marked `[ASK OWNER]`
- Word limits keep copy easy to scan
- A fourth prompt checks the output before publishing

The live preview uses built-in templates, not an AI model. The prompts are for refining the copy with AI.

## Tools used
TODO: keep only the ones you used (ChatGPT, Claude, Gemini, Lovable, Framer AI).
The app was built with help from Claude.

## Run and deploy
Open `index.html`. To publish: repository Settings > Pages > Deploy from a branch > `main` / root.

## Scaling
Add a business type by adding one entry to `TYPES` in `index.html`.
Next steps: Kannada and Hindi copy, and a secure backend for direct AI generation.
