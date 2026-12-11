# InteractUp Lounge: a reimagined website

A concept redesign of [www.interactup.in](https://www.interactup.in), built for the **InteractUp Nexus National Hackathon, Round 1: Website Reimagination Challenge**.

**Live website:** https://monika-kumari-dev933.github.io/interactup-site/
**Source code:** https://github.com/monika-kumari-dev933/interactup-site

## The idea

InteractUp speaks to very different people: students, colleges, companies and community members. One tone of voice cannot suit all of them. So this site lets every visitor choose **how the site talks to them**.

- **Professional** (default): clear, calm and confident, for colleges and companies.
- **Millennial**: friendly and encouraging.
- **Gen Z**: playful and casual, with slang kept to headings, buttons and small messages.

The switch is at the top of every page. It changes the wording across the whole site and remembers the choice. Facts such as numbers, initiative names and descriptions stay clear and the same in every voice.

## What is inside

Every section of the original website is covered:

| Page | What it does |
|---|---|
| Home Lounge | Hero, stats, all 13 initiatives with filters, FAQ |
| Immersion | The University Immersion Program, New Delhi Edition |
| Speak Booth | Random topic, 30-second timer, live speech transcript and a score for fluency, topic relevance, pace and filler words |
| Event Gallery | Filterable gallery of event photos |
| Streak Arena | Streak simulator and a LinkedIn post builder |
| Circle Matches | A 3-question quiz that recommends initiatives |
| Announcements | Community updates and open slots |
| National Core Committee | Member benefits, volunteer button and a demo team login |
| Startup Launch | Startup guidelines and a 5-step launch checklist |
| Mind Nutrients | How the peer-learning batches work |
| Impact & Brand | Impact numbers, live project tracks and campus collaboration |

## Experience and motion

- An animated opening intro: the InteractUp microphone-and-lotus logo blooms petal by petal, then the petals scatter.
- Falling petals, soft glowing light, a mouse-following spotlight and scroll reveals.
- The logo reacts in the Speak Booth: it spins and pulses faster while you speak.
- Motion switches off for visitors who have reduced motion turned on in their device settings.
- Works on laptop and mobile, with keyboard-friendly buttons.

## Tech

- Plain **HTML, CSS and JavaScript** in a single file (`index.html`). No frameworks and no build step.
- **Web Speech API** for the live transcript in the Speak Booth (works best in Chrome; a typing fallback is provided).
- **Inline SVG** for the logo and **Canvas** for the falling petals.
- Hosted free on **GitHub Pages**.

## Run it locally

1. Download or clone this repository.
2. Open `index.html` in any modern browser. Nothing else is needed.

## Tools and AI disclosure

- **Claude (Anthropic)** helped with design ideas, writing the code and testing.
- **Visual Studio Code** for editing, **GitHub** for source code and **GitHub Pages** for hosting.
- Content (initiative names, descriptions and numbers) comes from the public InteractUp website. Gallery photographs are sourced from Unsplash and background images were sourced from pinterest through Google. 

## Notes

- The team login is for demonstration purposes-only. Contact-style forms and Circle Matches are also demos; nothing is sent or stored.
- Streak level names are sample names.

Built by **Monika Kumari** for the InteractUp Nexus National Hackathon.
