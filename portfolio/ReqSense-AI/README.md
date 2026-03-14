<div align="center">

# ReqSense AI

### Requirements Intelligence Platform

**Turn stakeholder transcripts into structured product backlogs in seconds.**

</div>

## What is ReqSense AI?

Every product team has this problem. You spend an hour in a stakeholder meeting. Everyone talks. You take notes. Then you spend the next two days turning those notes into user stories, epics, and acceptance criteria — formatted correctly, consistent, and ready for the sprint board.

**ReqSense AI does that in under a minute.**

Paste in a transcript. The AI reads it, identifies clinical or business themes, generates epics, writes user stories in proper format, and produces acceptance criteria in Given/When/Then — all in one pass.

## Live Demo

**Try it now:** [reqsense-spark.lovable.app](https://reqsense-spark.lovable.app)

Paste any stakeholder transcript, meeting notes, or rough requirements and watch the backlog generate in real time.

## Features

- **Transcript to Backlog** — paste any stakeholder discussion, voice note, or rough requirements document
- **3-Prompt AI Chain** — extracts themes, generates epics, writes user stories and acceptance criteria in sequence
- **Structured Output** — every story follows the standard format: `As a [user], I want [goal] so that [outcome]`
- **Given/When/Then AC** — acceptance criteria in the exact format developers and testers use
- **JIRA-Ready** — output structured for direct import into any product management tool
- **Instant** — full backlog generated in under 60 seconds

## How It Works

```
Stakeholder Transcript
        |
        v
[Prompt 1] Extract clinical/business themes
        |
        v
[Prompt 2] Generate epics — one per theme
        |
        v
[Prompt 3] Write 3 user stories + 3 AC per epic
        |
        v
Structured Backlog (JSON → UI)
```

The 3-prompt chain is the core architecture. Each prompt builds on the output of the previous one. This is a standard agentic AI pattern — chained LLM calls with structured JSON output enforcement at each step.

## Example

**Input:**

> "We need the system to let doctors see patient history quickly. Nurses need to update vitals from a tablet. We need alerts when something critical happens."

**Output:**

### Epic 1: Patient History Access

> *As a doctor, I want to view a patient's full history in one screen so that I can make informed decisions without switching systems*

**AC:** Given I am logged in / When I search a patient / Then their history loads in under 2 seconds

### Epic 2: Bedside Vitals Entry

> *As a nurse, I want to update patient vitals from a tablet at the bedside so that I don't need to return to a workstation*

**AC:** Given I am on the ward / When I enter vitals / Then they sync to the EMR in real time

### Epic 3: Critical Alert Notifications

> *As a clinician, I want to receive instant alerts for critical patient changes so that I can respond before the situation escalates*

## Tech Stack

| Layer | Technology |
|-------|-----------|
| Frontend | Lovable (React + Tailwind) |
| Backend / AI Logic | Cursor (Python + FastAPI) |
| AI Engine | Anthropic Claude API (`claude-sonnet-4`) |
| Prompt Pattern | 3-prompt chained LLM calls |
| Output Format | Structured JSON parsed to dynamic UI |
| Deployment | Lovable cloud |

## Architecture

```
User Input (transcript)
        |
   FastAPI Backend
        |
   Anthropic Claude API
   ┌────────────────────┐
   │  Prompt 1          │  → themes[]
   │  Prompt 2          │  → epics[]
   │  Prompt 3          │  → stories[] + AC[]
   └────────────────────┘
        |
   JSON Response
        |
   React Frontend (Lovable)
        |
   Rendered Backlog
```

## Run Locally

```bash
# Clone the repo
git clone https://github.com/vibhavpamidi/reqsense-ai
cd reqsense-ai

# Install dependencies
pip install -r requirements.txt

# Add environment variables
cp .env.example .env
# Add your ANTHROPIC_API_KEY to .env

# Run backend
uvicorn main:app --reload

# Frontend runs via Lovable or open index.html
```

**Requirements:**

- Python 3.11+
- Anthropic API key (get one at [console.anthropic.com](https://console.anthropic.com))

## Screenshots

**Input Screen** — paste transcript or upload document

*(Screenshot placeholder — add after first run)*

**Backlog Output** — epics, stories, and AC rendered in cards

*(Screenshot placeholder — add after first run)*

## What I Learned Building This

- **Prompt engineering for structured output** — getting Claude to return consistent JSON across hundreds of calls requires careful system prompting and output validation
- **Chained LLM calls** — each prompt uses the output of the previous as context, building up a complete picture in stages
- **0-to-1 product execution** — from identifying the problem to shipping a live product, solo, in days

## Part of a Larger Portfolio

ReqSense AI is one of three AI products I built to solve documentation and compliance gaps in different industries:

| Product | Problem | Market |
|---------|---------|--------|
| **ReqSense AI** | Transcript to backlog automation | Cross-industry |
| **HealthFlow AI Agent** | Autonomous NHS clinical documentation | UK Healthcare |
| **VaidyaFlow AI** | ABDM-compliant hospital IT requirements | Indian Healthcare |

## Author

**Vibhav Pamidi** — AI Product Manager and Technology Consultant

- MBA (Merit, Dean's List) — University of Southampton
- 5+ years in Healthcare IT — Carelon Global Solutions
- Pega Certified System Architect (PCSA)

[LinkedIn](https://linkedin.com/in/vibhavpamidi) | [Email](mailto:vibhav.pamidi@gmail.com)

<div align="center">

**Built solo with Cursor + Lovable + Claude API**

</div>
