# Oyunkurucu

**"Kendi oyununu kur." (Build your own game.)** An AI-powered startup advisor that turns a CV, a portfolio and a few questions into business ideas, a business model, a startup cost estimate and a first-customer plan.

The user interface is currently in Turkish.

![Start screen](ekran.png)

> **Important:** The AI features work only when the page runs as an Artifact on claude.ai. If you open `index.html` locally or through GitHub Pages, the interface loads, but CV analysis, idea generation and planning do not work.

## Purpose

People who want to start a business often do not know where to begin. Oyunkurucu aims to give them a realistic starting plan based on their capital, time, skills and interests.

## Features

- Skill extraction from a CV and portfolio (PDF, DOCX, TXT, images), or manual entry without a CV
- Review and correction of the extracted skills
- Step-by-step, conditional question flow with a progress bar
- Business ideas based on web research into current and future needs
- Idea customization, new idea requests and selection from earlier ideas
- Business model, cost table, budget warning, first-customer plan and risks
- Current price check through web search
- Plan download as a Markdown file
- Private per-user saving, with "continue" and "start over" options

## How it works

1. Press **Başla** (Start).
2. Upload your CV and portfolio, or type your skills.
3. Check the extracted skill list.
4. Answer the basic questions (city, status, time, budget, risk, interests) and see the first ideas.
5. Optionally narrow the ideas with preference questions.
6. Choose an idea and answer questions about equipment and network.
7. Review and download your plan.

There are at most 18 questions, and some are optional.

## Technical overview

A single-file web app (HTML, CSS, vanilla JavaScript) with no build or installation step.

| Component | Role |
|---|---|
| Claude `sample` | CV analysis, ideas, plan and web search |
| Claude `db` and `user` | Private per-user storage |
| Claude `downloads` | Plan download |
| pdf.js 3.11.174 | PDF reading |
| mammoth.js 1.6.0 | DOCX reading |
| Google Fonts | Inter and Space Grotesk |

## Privacy

- The CV file itself is not stored. The extracted skills, answers, ideas and plan are stored.
- The app tries to remove email addresses and phone numbers from CV and portfolio text before sending it. The filter is not perfect and does not apply to manually typed text or images.
- Web research receives interests, excluded sectors and idea requests. The price check receives the city, idea title and cost items.

## Limitations

- Cost and income figures are estimates, not investment, legal or tax advice.
- AI calls count against the user's own Claude usage limit and stop temporarily when it is reached.
- Web search may not be available in every view.

## Files

```
index.html   the whole application
README.md    project description
ekran.png    start screen image
```

## Future work

- Standalone deployment with its own server and API key management
- English interface
- Side-by-side comparison of multiple plans

## Credits

Developed with the help of Claude.
