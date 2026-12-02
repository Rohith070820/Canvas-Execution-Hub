# Canvas Execution Hub

A product proposal and clickable prototype for adding team-based project execution, faculty-verified portfolios and faculty oversight tools to Canvas, so coursework ends in something a student has shipped and can show.

**[Live prototype](https://rmk-vissionforcanvas.netlify.app/)**

> Independent student concept for a product management case study. Not affiliated with or endorsed by Instructure. The prototype is a static mock: the teams, progress figures, grades and credentials shown in it are sample data.

![Project workspace screen](docs/screenshots/05-project-workspace.png)

## The problem

> "Knowledge exists, but execution does not."

The proposal looks at the same gap from three sides:

| Who | What they experience | What they need |
|---|---|---|
| Students | They know the theory but have rarely built something end to end, and group projects lack structure and accountability | Structured execution and credible proof, inside the platform they already use |
| Faculty | Running real projects across many teams is messy, and evaluating execution and collaboration feels subjective | Tools that reduce overhead instead of adding to it |
| Recruiters | Resumes and certificates do not reliably signal ability | Verifiable, structured evidence of execution |

Canvas already holds the course content, the rubrics, the deadlines and the faculty. The argument is that execution tools belong there, not in a separate app.

## The proposal

**1. Project Workspace.** A four-step flow that turns a course project into a committed team:

1. Browse projects by domain and see which role slots are open.
2. Choose a position (Product Manager, UX Designer or AI Developer), each with fixed deliverables and skills.
3. Commit and join: introduce yourself, list skills, set weekly availability and accept three agreements. The role is then locked.
4. Work in a sprint workspace with a task board, milestones, team progress, and mentor and faculty feedback.

**2. Verified Portfolio.** A completed project becomes a faculty-verified record: the role held, milestones completed, artifacts, a decision log and contribution activity, shareable with recruiters.

**3. Faculty Oversight.** One dashboard for every team in a course: milestone and task progress, at-risk signals with a one-click check-in, an evaluation rubric and cohort-level numbers.

## Prototype walkthrough

The prototype is one HTML file. Use the left navigation to move between screens.

| Screen | What to look at | Screenshot |
|---|---|---|
| Why Canvas Needs This | The case for the feature across students, faculty and recruiters | [view](docs/screenshots/01-research-dashboard.png) |
| Step 1: Browse Projects | Project cards with domain filters and open role slots | [view](docs/screenshots/02-browse-projects.png) |
| Step 2: Choose Position | Role cards with locked deliverables; filled roles are disabled | [view](docs/screenshots/03-choose-position.png) |
| Step 3: Commit and Join | Team intro, skills, availability grid and agreements | [view](docs/screenshots/04-commit-and-join.png) |
| Step 4: Your Workspace | Sprint task board, milestones, team and feedback | [view](docs/screenshots/05-project-workspace.png) |
| Verified Portfolio | Credentials, project artifacts, decision log, contribution activity | [view](docs/screenshots/06-verified-portfolio.png) |
| Faculty Oversight | All-teams progress, at-risk signals, evaluation rubric | [view](docs/screenshots/07-faculty-oversight.png) |
| Success Metrics | Proposed KPIs, rollout phases and revenue streams | [view](docs/screenshots/08-success-metrics.png) |
| Competitive Landscape | Feature comparison matrix and positioning | [view](docs/screenshots/09-competitive-landscape.png) |

## Survey dashboard

The research screen draws on an online form answered by people who identified as students, faculty or recruiters between 15 January and 16 February 2026. [survey-dashboard.html](survey-dashboard.html) shows every question as a chart, and clicking a bar filters all the other charts by that answer.

![Survey dashboard](docs/screenshots/10-survey-dashboard.png)

The answers are self-reported and were not verified, so the figures are directional. The dashboard's "About the data" tab lists what is and is not documented. It holds coded answers only: no names, contact details or timestamps.

## Proposed success metrics

| Metric | Target | Why it matters |
|---|---|---|
| Project completion rate per cohort | 80%+ | Primary student success measure |
| Verified portfolio rate | 100% of completed projects | The core differentiator |
| Faculty repeat usage | 70%+ re-run it the next term | Institutional stickiness |
| Canvas daily active usage | +35% | Students open Canvas to coordinate, not only for deadlines |
| Recruiter contact rate after viewing a verified portfolio | 30%+ | External hiring value |
| Time to first demo | 14 days | Activation quality |

## Proposed rollout

| Phase 1: Foundation | Phase 2: Engagement | Phase 3: Verified portfolio | Phase 4: Scale |
|---|---|---|---|
| Team formation tool | Decision log and contribution tracking | Faculty-verified portfolio generation | Rollout across university systems |
| Role-based project workspace | Faculty rubric and evaluation tools | Public portfolio sharing link | Enterprise and recruiter access tier |
| Milestone and task board | Mentor feedback workflows | Recruiter-facing portfolio view | AI-powered project recommendations |
| Pilot with 3 courses | At-risk student detection | Paid tier feature | Industry mentor integration |

## Proposed business model

| Revenue stream | Customer | Pricing assumption |
|---|---|---|
| Execution Hub add-on | University department | $3K to $5K per course |
| Department program license | Department chair | $20K to $60K per year |
| Student portfolio premium | Individual student | $19 per month or $99 one-time |
| Recruiter portfolio access | Hiring teams | $200 to $500 per seat per year |

## Competitive positioning

The prototype compares Canvas with the Execution Hub against Canvas today, online course platforms, GitHub Education, a build fellowship and Microsoft Teams for Education on six capabilities: cross-functional teams, faculty oversight, verified portfolio, milestone workflow, institutional fit and decision log. The position it argues for is the combination: Canvas already has the course content, the faculty trust and the students' daily habit.

## What's in this repo

```
.
├── README.md
├── index.html             Interactive prototype (single file)
├── survey-dashboard.html  Interactive survey dashboard (single file)
└── docs/
    └── screenshots/       One image per screen, plus the survey dashboard
```

## Run it locally

Download `index.html` and open it in a browser. There is no build step and nothing to install: it is plain HTML, CSS and JavaScript, with the Lato font loaded from Google Fonts.

## Related

[Canvas Unified Collaboration Hub (ISCCS)](https://github.com/Rohith070820/Canvas-Unified-Collaboration-Hub-ISCCS-): a companion proposal for messaging, calendar and AI coordination inside Canvas.

## Credits

Product proposal and prototype by Rohith Kannambadi Mahendra ([LinkedIn](https://www.linkedin.com/in/rohith-k-m/) · [portfolio](https://rohith-kannambadi-mahendra.netlify.app/)).

"Canvas" is a trademark of Instructure, Inc.
