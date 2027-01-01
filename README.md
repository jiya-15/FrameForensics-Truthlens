# FrameForensics-Truthlens
An autonomous multi-agent AI system that verifies media and shows its evidence, not just a score.

# Milestone Plan: Frame Forensics

## Team

| | |
|---|---|
| **Team name** | Frame Forensics |
| **Track** | Private & Verifiable AI |
| **Team lead** | Jiya Bhosale ([@jiya-15](https://github.com/jiya-15)) |
| **Team repository** | Frame Forensics |
| **Ideathon presentation** | [View presentation](https://drive.google.com/file/d/1mMTQWn3fKCpgvRKAsyHGKWuCPy-g31fo/view) |

| Member | GitHub handle |
|---|---|
| Jiya Bhosale | [jiya-15](https://github.com/jiya-15) |
| Abhishek Gupta | [Abhishek-C11](https://github.com/Abhishek-C11) |
| Saish | [saishh1608](https://github.com/saishh1608) |
| Apurva Dabe | [apurvadabe2008-cloud](https://github.com/apurvadabe2008-cloud) |

## Overview

**The problem:** AI-made photos are easy to create and hard to spot by eye.

**What the agent does:** It checks the file, reads its details, runs the detection model, then explains the result and its limits. It never claims proof.

**Who the users are:** Students and ordinary people who want to check a photo before believing or sharing it.

**Why it matters:** Fake photos can mislead people and harm someone's reputation.

## Project details

**Tech stack:** Python, Streamlit (web page), and a ready-made AI-image detection model from Hugging Face (chosen in month 2 after comparing at least 2 models on the same photos; we check each model's licence and record the choice in a decision note).

**Architecture:**

User uploads a photo -> app checks type and size -> reads file details -> model scores it -> app shows "likely AI-made", "likely real" or "not sure", with a short reason

**Result rule (proposed, tune in month 2):** AI score 0.70 or higher = likely AI-made; 0.30 or lower = likely real; otherwise not sure.

**Agent limits:** One pass per photo, one model call, a time limit, no actions outside the app. The team can switch the app off from the hosting dashboard.

**Data and tools:** The app uses the photo the user uploads and the detection model. Photos may show real people, so personal data may be involved. The model runs inside our app, so photos are not sent to a third-party AI service. The app will not save or log uploaded photos. For testing we will use our own photos, or photos we have permission to use.

**Mockups (optional):** One screen with an upload button, a photo preview and the result.

## Out of scope

- Checking video or audio
- Guaranteeing that a photo is real or fake
- Identifying people in photos
- Training our own model

## Standard deliverables

| # | Deliverable | Specification | How to verify |
|---|---|---|---|
| 0a | Licence | MIT, added in month 2 | Licence file present (checked once, in month 2) |
| 0b | Documentation | A README with setup and run steps, updated as features are added | Mentor follows the README and the app runs |
| 0c | Testing guide | Simple tests for the main functions, with steps to run them | Mentor runs the tests and they pass |
| 0d | Short write-up | A short post each month on what we built | Post linked in the delivery report |
| 0e | Decision notes | For each important choice: what we chose, what we rejected and why | Notes present in the repository |

## Deliverables by month

### Month 2: Core agent

| # | Deliverable | Specification | How to verify |
|---|---|---|---|
| 1 | Photo check | User uploads a photo and gets "likely AI-made", "likely real" or "not sure" | Upload 5 known photos; each shows a result and score, and the same photo gives the same result twice |
| 2 | Model comparison | At least 2 models tried on a small labelled set | Read the decision note |

### Month 3: Safe and private

| # | Deliverable | Specification | How to verify |
|---|---|---|---|
| 1 | Safe uploads | Only real JPG and PNG images up to 10 MB are accepted, checked by file content, not just the name | Upload a PDF, a PDF renamed to .jpg, a broken image and an oversized image; all are rejected with a clear message |
| 2 | Privacy | Uploaded photos are not saved, and the page says the result is not guaranteed | Check the project folder, temporary files and logs after an upload; read the notice on the page |

### Month 4: Real-world testing

| # | Deliverable | Specification | How to verify |
|---|---|---|---|
| 1 | Test report | Test at least 100 photos (50 real, 50 AI-made, several generators, some compressed or screenshotted), separate from those used to tune thresholds. Record correct, wrong, "not sure", false alarms and time per photo. Proposed target: at least 70% correct overall, and report it honestly if missed | Read the table and repeat 3 of the tests |

### Month 5: Improve and deploy

| # | Deliverable | Specification | How to verify |
|---|---|---|---|
| 1 | File information | Show the photo's basic details, such as size and format. Location data is not displayed, and missing details are not treated as proof of AI | Upload a photo and see its details |
| 2 | Online app | Complete the Gate 2 safety check, then put the app online | Open the link and check a photo |

### Month 6: Final package and pitch (Gate 3)

Safety and privacy note, testing report (with cost per task), technical report, demo video and final pitch.

### Final evaluation package (month 6)

| Deliverable | What it must show |
|---|---|
| Working agent | Solves the problem in this plan, end to end |
| Public GitHub repository | Clean code, a licence, setup instructions anyone can follow, no secrets, every change merged through a reviewed pull request |
| Decision notes | One short note per significant design choice, written by the team |
| Safety and privacy note | What the agent can and cannot do, loop limits, sandboxing, how personal data is handled, how a human stops it |
| Testing report | What it was tested with (real users or real data), what worked, what failed, cost per task |
| Technical report (4 to 6 pages) | Architecture, models and tools used, evaluation results, next steps |
| Demo video (3 minutes) | The agent solving a real task, start to finish |
| Final pitch | 5-minute live demo and pitch, plus Q&A |

## Gates

These apply to every team and are not up for change:

- **Gate 1:** this plan is approved by the mentor, at the end of month 1.
- **Gate 2:** a flexible safety check with your mentor before real people use your agent, at any Build Day or office hours. It covers loop limits, secret handling, human approval for risky actions, a way to switch the agent off, and sandboxing where the tools need it. It is guidance, not pass or fail; only real personal data and exposed keys must be fixed before a pilot.
- **Gate 3:** final evaluation in month 6 by the mentor panel. ISTE publishes the results.

## Changes to this plan

| Date | Change | Reason | Mentor approved |
|---|---|---|---|
| | | | |

