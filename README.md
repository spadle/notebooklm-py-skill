# NotebookLM Skill for Claude Code

> Turn your development workflow into a knowledge-powered content machine.

A Claude Code skill that integrates [Google NotebookLM](https://notebooklm.google.com/) into your development workflow via the [`notebooklm-py`](https://github.com/teng-lin/notebooklm-py) CLI. No slash commands needed — Claude automatically activates this skill when it detects relevant context.

Feed your project sources. Ask questions. Generate deliverables. Track progress. All from your terminal.

---

## See It in Action

Here's an infographic generated entirely from a Claude Code session — no browser, no copy-paste, no manual effort:

![Infographic Example](assets/example_infographic.png)

*Generated from a single YouTube video source about Claude Code Worktrees. The CLI handled generation, polling, and download — all in one seamless flow.*

**The full flow:**
```
You: "Generate a professional infographic from my notebook"

Claude: Sets active notebook → generates infographic → waits for completion → downloads to your desktop

Result: A polished infographic saved locally, ready to share.
```

---

## What It Does

This skill turns NotebookLM into three powerful tools for your project:

### 1. Knowledge Base (RAG-Powered Q&A)

Feed your project with any source type and ask questions grounded in your actual materials — not hallucinated answers.

**Supported Sources:**

| Source Type | Examples |
|---|---|
| Web Pages | Documentation sites, blog posts, articles |
| PDFs | Architecture docs, specs, research papers |
| YouTube Videos | Tutorials, conference talks, walkthroughs |
| Google Drive | Docs, Slides, Sheets, audio, video files |
| Plain Text | Meeting transcripts, notes, code snippets |
| Files | DOCX, Markdown, CSV, images |

**What you can ask:**
```
"Add the API docs and architecture PDF to the project notebook"
"What do our sources say about rate limiting best practices?"
"Summarize the key decisions from all our meeting notes"
"Compare what source A says vs source B about authentication"
"Find all mentions of database migration across our docs"
```

### 2. Content Engine (9 Artifact Types)

Generate polished deliverables directly from your project knowledge. Every artifact is grounded in your actual sources.

| Artifact | What You Get | Best For |
|---|---|---|
| **Slide Deck** | Presentation slides (PDF/editable) | Client demos, sprint reviews, stakeholder meetings |
| **Report** | Briefing doc, study guide, or blog post | Executive summaries, documentation, content marketing |
| **Audio Overview** | Podcast-style discussion (WAV) | Async stakeholder updates, commute-friendly briefings |
| **Video** | Explainer or cinematic video (MP4) | Team announcements, project showcases |
| **Quiz** | Interactive questions (HTML/JSON) | Team training, knowledge validation |
| **Flashcards** | Study cards (HTML/JSON) | Onboarding, certification prep |
| **Infographic** | Visual summary (PNG) | Architecture overviews, project snapshots |
| **Mind Map** | Concept map (JSON) | Brainstorming, relationship visualization |
| **Data Table** | Structured extraction (CSV) | Data analysis, comparison matrices |

**Customization options per artifact:**

```
Audio:     deep-dive | brief | critique | debate       (short/default/long)
Video:     explainer | brief | cinematic                (10 visual styles)
Report:    briefing-doc | study-guide | blog-post | custom prompt
Slides:    detailed-deck | presenter-slides             (short/default)
Quiz:      easy | medium | hard                         (fewer/standard/more)
Infographic: landscape | portrait | square              (11 visual styles)
```

**Example prompts:**
```
"Create a slide deck focusing on our Phase 2 roadmap and metrics"
"Generate a study guide for new team members joining the project"
"Make a podcast-style audio overview of this week's architecture decisions"
"Build a quiz to test the team's understanding of our API design"
"Create a professional infographic showing our system architecture"
```

### 3. Project Tracker (Roadmaps, Tasks, Decisions)

Use NotebookLM notes as a lightweight but persistent project management layer. Track everything, then generate reports from your tracking data.

**What you can track:**

```
Roadmaps     → Phase planning with status markers and target dates
Tasks        → Task lists per sprint/phase with assignments
Progress     → Timestamped logs of what was accomplished
Decisions    → Architectural choices with context and rationale
Meetings     → Notes with attendees, discussion, and action items
Blockers     → Tracked impediments with status and resolution
Retrospectives → What went well, what didn't, and action items
```

**Example prompts:**
```
"Set up project tracking for Project Alpha with a 3-phase roadmap"
"Update the roadmap — Phase 1 auth module is complete"
"Log today's progress: finished API rate limiting, started integration tests"
"We decided to use PostgreSQL over MongoDB — log this decision with rationale"
"Create meeting notes for today's sprint planning"
"What blockers have we hit this month?"
"Generate a retrospective report for Phase 1"
```

**The magic: tracking feeds content generation.** Your progress logs, decision records, and roadmap updates become the sources for auto-generated reports, presentations, and summaries.

```
Accumulated progress notes  →  "Generate a stakeholder progress report"
Decision logs               →  "Create a slide deck of key architectural decisions"
Meeting notes               →  "Summarize all action items from this sprint"
Roadmap + progress          →  "Make an infographic of our project timeline"
```

---

## Real-World Scenarios

### Scenario 1: New Project Kickoff
```
You: "I'm starting Project Alpha. Here's the spec doc and the competitor analysis PDF.
      Set up a knowledge base and initial roadmap."

Claude:
  1. Creates notebook "Project Alpha"
  2. Adds spec doc and PDF as sources
  3. Waits for indexing
  4. Creates [ROADMAP] note with phases extracted from the spec
  5. Creates [TASKS] note for Phase 1
  6. Confirms everything is ready
```

### Scenario 2: Mid-Sprint Progress Update
```
You: "I just finished implementing the auth module and fixed the CORS bug.
      Update the tracker and let me know what's next."

Claude:
  1. Creates [PROGRESS] 2026-03-20 entry
  2. Updates [ROADMAP] marking auth as complete
  3. Updates [TASKS] checking off completed items
  4. Reads remaining tasks and reports what's next
```

### Scenario 3: Client Demo Prep
```
You: "We have a client demo Friday. Create a presentation
      covering what we've built and what's coming next."

Claude:
  1. Reviews all progress notes and roadmap
  2. Generates slide deck with instructions focused on achievements + roadmap
  3. Waits for generation
  4. Downloads the PDF to your local machine
  5. Ready to present — no PowerPoint needed
```

### Scenario 4: New Developer Onboarding
```
You: "A new developer is joining Monday. Create onboarding materials
      from our project docs."

Claude:
  1. Generates a study guide (report) covering the project architecture
  2. Creates flashcards for key concepts and terminology
  3. Builds a quiz to validate understanding
  4. Downloads all three as HTML/PDF files
  5. Ready to share with the new team member
```

### Scenario 5: Sprint Retrospective
```
You: "Phase 1 is done. Run a retrospective — what went well,
      what didn't, and what should we change?"

Claude:
  1. Queries all progress notes, blocker records, and meeting notes
  2. Asks NotebookLM to analyze patterns across the sprint
  3. Creates [RETRO] Phase 1 note with findings
  4. Generates a retrospective report (PDF)
  5. Suggests improvements for Phase 2
```

### Scenario 6: Research & Context Gathering
```
You: "I need to evaluate whether to use Redis or Memcached for our
      caching layer. Here are three comparison articles."

Claude:
  1. Adds the three URLs as sources
  2. Waits for indexing
  3. Asks targeted questions: performance, scaling, persistence, ecosystem
  4. Logs the decision with full rationale
  5. Optionally generates a briefing doc to share with the team
```

---

## Why Use This for Project Management?

Most AI coding assistants forget everything between sessions. Your decisions, progress, blockers, and roadmap vanish the moment you close the terminal. This skill solves that.

### The Core Problem

```
Monday:    "We decided to use Redis for caching because..."
Wednesday: New Claude session. It has no idea what you decided or why.
Friday:    You explain the same context for the third time.
```

### How This Skill Fixes It

NotebookLM acts as your project's **persistent brain**. Every decision, progress update, and meeting note is stored, indexed, and queryable — across sessions, across days, across months.

```
Monday:    "Log decision: using Redis for caching because of pub/sub support"
           → Saved as [DECISION] Caching Strategy

Wednesday: "What caching strategy did we decide on?"
           → Claude queries NotebookLM → "You chose Redis on Monday because..."

Friday:    "Generate a progress report for the stakeholder meeting"
           → Report auto-generated from all your tracked progress and decisions
```

### Key Benefits

#### 1. Nothing Gets Lost

Every piece of project context survives across Claude Code sessions. Decisions you made three weeks ago, blockers you resolved last sprint, the rationale behind your architecture — it's all there, queryable anytime.

```
You (3 weeks later): "Why did we switch from REST to GraphQL?"

Claude: Queries [DECISION] API Strategy note →
        "On March 5th, the team decided to switch to GraphQL because:
         - Frontend needed flexible queries for the dashboard
         - REST was causing over-fetching on mobile (3x bandwidth)
         - The schema-first approach aligned with the new type system"
```

#### 2. Tracking Feeds Deliverables Automatically

This is where it gets powerful. Your day-to-day tracking notes aren't just records — they become the **raw material** for polished deliverables. No more scrambling before a meeting to remember what happened.

```
Week 1:  [PROGRESS] Completed auth module, set up CI pipeline
Week 2:  [PROGRESS] Built user dashboard, fixed 12 bugs
Week 3:  [PROGRESS] Integrated payment system, load testing passed
Week 4:  [DECISION] Switched to Redis, [BLOCKER] Third-party API down

End of month: "Create a slide deck for the board meeting"

→ Claude generates a presentation pulling from ALL your progress notes,
  decisions, and resolved blockers — with accurate timelines and context.
  No manual assembly required.
```

#### 3. Queryable Project History

Instead of scrolling through Slack threads, email chains, or scattered docs, just ask:

```
"What were all the blockers we hit during Phase 2?"
"List every architectural decision we've made this quarter"
"Summarize what each team member accomplished last sprint"
"What action items from the March 15 meeting are still open?"
"How has our API design evolved since the initial spec?"
```

NotebookLM searches across ALL your sources and notes — meeting records, progress logs, decision docs, external references — and gives grounded answers with citations.

#### 4. Zero Context Switching

Traditional project management means juggling multiple tools:

| Without This Skill | With This Skill |
|---|---|
| Open Jira to update tickets | "Update the roadmap, auth is done" |
| Open Confluence to write meeting notes | "Log meeting notes: we discussed..." |
| Open Google Slides to make a deck | "Generate a slide deck for Friday's demo" |
| Open Notion to check decisions | "What did we decide about the database?" |
| Open email to send a status update | "Generate a progress report and share the notebook" |

Everything happens in your terminal, in the same session where you're writing code.

#### 5. Lightweight but Structured

This isn't trying to replace Jira for a 50-person team. It's designed for the way developers actually work — you're already in Claude Code writing code, so tracking should happen right there.

```
Heavy tools:   Create epic → create story → create subtask → update board → move card
This skill:    "I finished the auth module, update the tracker"
```

The structured note conventions (`[ROADMAP]`, `[TASKS]`, `[PROGRESS]`) give you enough organization to stay on top of things without drowning in process.

### Project Management Lifecycle — Full Example

Here's a complete walkthrough of managing a project from start to finish:

#### Phase 0: Project Setup
```
You: "I'm starting a food delivery app. Here's the PRD and the competitor
      analysis. Set up the project."

Claude:
  → Creates notebook "Food Delivery App"
  → Adds PRD and competitor PDF as sources
  → Creates [ROADMAP] with 4 phases:
      Phase 1: User & Restaurant Onboarding  (Target: Apr 15)
      Phase 2: Order & Payment System         (Target: May 15)
      Phase 3: Delivery Tracking              (Target: Jun 15)
      Phase 4: Analytics & Admin Dashboard    (Target: Jul 15)
  → Creates [TASKS] Phase 1 with initial breakdown
```

#### Phase 1: Active Development
```
Day 1:
You: "Set up the monorepo with Next.js frontend and FastAPI backend"
You: "Log progress — scaffolding complete, CI/CD pipeline configured"
  → [PROGRESS] 2026-04-01: Project scaffolding and CI/CD setup complete

Day 3:
You: "We had a meeting with the restaurant team. They need bulk menu upload
      via CSV. Log this and add it to the tasks."
  → [MEETING] 2026-04-03 Restaurant Team Sync
  → [TASKS] updated with "CSV bulk menu upload" added to Phase 1

Day 5:
You: "The Stripe API doesn't support our region. This is blocking payments."
  → [BLOCKER] Stripe Regional Support — investigating alternatives

Day 7:
You: "Resolved the payment blocker — switching to PayMongo. Log the decision."
  → [DECISION] Payment Gateway: PayMongo over Stripe
    Reason: Stripe doesn't support PH region, PayMongo has local acquiring
  → [BLOCKER] updated: RESOLVED — switched to PayMongo

Day 10:
You: "Auth module done, restaurant onboarding flow done. Update the roadmap."
  → [ROADMAP] updated:
      Phase 1: [x] Auth module [x] Restaurant onboarding [~] Menu management [ ] User profiles

Day 14:
You: "Phase 1 is wrapping up. Give me a status check."
  → Claude queries all notes →
    "Phase 1 is 75% complete. Remaining: user profiles and menu search.
     1 blocker was resolved (payment gateway). 1 scope addition (CSV upload).
     You're 1 day ahead of the April 15 target."
```

#### Phase 1 Close: Retrospective
```
You: "Phase 1 is done. Run the retro and create a report for the stakeholders."

Claude:
  → Queries all [PROGRESS], [BLOCKER], [DECISION], [MEETING] notes from Phase 1
  → Creates [RETRO] Phase 1:
      What went well: Fast onboarding flow, clean CI/CD setup
      What didn't: Payment gateway surprise delayed by 2 days
      Lesson learned: Validate third-party service regional support earlier
  → Generates a PDF report summarizing Phase 1 achievements
  → Generates a slide deck for stakeholder presentation
  → Downloads both to local machine
```

#### Phase 2: Knowledge Compounds
```
You: "Starting Phase 2. What do we know about payment integration
      from our research and the PayMongo decision?"

Claude:
  → Queries NotebookLM across all sources and notes
  → "Based on the [DECISION] Payment Gateway note and the PRD:
     - PayMongo supports GCash, Maya, and card payments
     - You decided on PayMongo on April 5th due to regional support
     - The PRD requires split payments for delivery + restaurant
     - Competitor analysis shows GrabFood uses a similar model"

  → All context is available instantly, no re-explanation needed
```

#### Cross-Phase: Generating Content Anytime
```
Week 6: "Create onboarding materials for two new developers joining Phase 3"
  → Study guide generated from all project sources
  → Flashcards covering key architecture decisions
  → Quiz on API design and data models
  → All downloaded as HTML files, ready to share

Week 8: "The investor wants a project overview. Make a podcast-style summary."
  → Audio overview generated from roadmap + progress notes
  → Downloaded as WAV, investor listens on their commute

Week 10: "Create an infographic showing our system architecture for the docs site"
  → Infographic generated from architecture sources
  → Downloaded as PNG, dropped into the documentation
```

### Comparing Approaches

| Aspect | Scattered Notes | Jira/Linear | This Skill |
|---|---|---|---|
| **Setup time** | 0 min | 30-60 min | 2 min |
| **Context switching** | High (multiple apps) | Medium (separate app) | None (same terminal) |
| **Queryable history** | No | Limited search | Full RAG Q&A |
| **Auto-generates reports** | No | No | Yes |
| **Auto-generates slides** | No | No | Yes |
| **Survives across sessions** | Depends on tool | Yes | Yes |
| **Grounded in actual docs** | No | No | Yes |
| **Works while coding** | No | No | Yes |
| **Learning curve** | Low | High | Low |

---

## How Auto-Activation Works

The skill activates automatically when Claude detects relevant context in your conversation. No `/notebooklm` command needed — just describe what you need naturally.

**Trigger categories:**

| Category | Keywords & Patterns |
|---|---|
| **Knowledge** | research, sources, knowledge base, documentation, reference, "add to notebook" |
| **Content** | slides, presentation, report, podcast, audio, quiz, flashcards, infographic, mind map |
| **Tracking** | roadmap, milestone, progress, sprint, tasks, retrospective, decision log |
| **Actions** | track this, update progress, log decision, generate report, create presentation |
| **Queries** | "what do our sources say", "summarize", "brief me", "what's the status" |

---

## Prerequisites

### 1. Install the CLI

```bash
# Install pipx if you don't have it
pip install pipx
pipx ensurepath

# Install notebooklm-py globally
pipx install notebooklm-py

# Install browser automation for login
pipx inject notebooklm-py playwright
```

Then install the Chromium browser. Find your pipx venv path first:
```bash
pipx environment    # Look for PIPX_LOCAL_VENVS path
```

Then run:
```bash
<venv-path>/notebooklm-py/Scripts/playwright install chromium    # Windows
<venv-path>/notebooklm-py/bin/playwright install chromium        # macOS/Linux
```

### 2. Authenticate

```bash
notebooklm login
```

A browser opens — sign into your Google account, wait for the NotebookLM homepage, then press Enter in the terminal.

### 3. Install the Skill

#### Option A: Install from GitHub (Recommended)

```bash
claude skill install spadle/notebooklm-py-skill
```

#### Option B: Manual Installation

Clone this repo and register it as a Claude Code plugin:

```bash
git clone https://github.com/spadle/notebooklm-py-skill.git ~/.claude/plugins/notebooklm-py-skill
```

Then add to your `~/.claude/plugins/installed_plugins.json`:

```json
{
  "notebooklm@local": [
    {
      "scope": "user",
      "installPath": "<path-to-cloned-repo>"
    }
  ]
}
```

### 4. Verify Installation

Start a new Claude Code session and try:
```
"List my NotebookLM notebooks"
```

If Claude runs `notebooklm list` and shows your notebooks, you're all set.

---

## Note Conventions

The skill uses structured note naming for organization:

| Prefix | Purpose | Example |
|--------|---------|---------|
| `[ROADMAP]` | Master project roadmap | `[ROADMAP] Project Alpha` |
| `[TASKS]` | Task lists per phase/sprint | `[TASKS] Phase 1` |
| `[PROGRESS]` | Timestamped progress logs | `[PROGRESS] 2026-03-20` |
| `[DECISION]` | Decision records | `[DECISION] Auth Strategy` |
| `[MEETING]` | Meeting notes | `[MEETING] 2026-03-20 Sprint Planning` |
| `[BLOCKER]` | Tracked blockers | `[BLOCKER] API Credentials Pending` |
| `[RETRO]` | Retrospective notes | `[RETRO] Phase 1` |

### Status Markers in Roadmaps
```
[ ]  Planned
[~]  In Progress
[x]  Completed
[!]  Blocked
```

---

## Artifact Quick Reference

### Generate
```bash
notebooklm generate audio                    # Podcast overview
notebooklm generate audio --format debate    # Debate format
notebooklm generate video                    # Video explainer
notebooklm generate cinematic-video          # Veo 3 cinematic (AI Ultra)
notebooklm generate report                   # Briefing doc
notebooklm generate report --format blog-post # Blog post
notebooklm generate slide-deck               # Presentation
notebooklm generate quiz --difficulty hard   # Hard quiz
notebooklm generate flashcards               # Flashcard set
notebooklm generate infographic --style professional  # Professional infographic
notebooklm generate mind-map                 # Mind map (JSON)
notebooklm generate data-table               # Structured data (CSV)
```

### Download Locally
```bash
notebooklm download audio ./output.wav
notebooklm download video ./output.mp4
notebooklm download report ./report.pdf
notebooklm download slide-deck ./deck.pdf
notebooklm download quiz ./quiz.html
notebooklm download flashcards ./cards.html
notebooklm download infographic ./infographic.png
notebooklm download data-table ./data.csv
```

Every artifact is generated from your sources, downloaded to your local machine, and ready to use — no browser needed.

---

## Windows Users

If you see Unicode encoding errors (common with Korean or other non-Latin locales), set this environment variable before CLI calls:

```bash
set PYTHONIOENCODING=utf-8
```

The skill handles this automatically when running CLI commands.

---

## Architecture

```
Your Conversation with Claude Code
        │
        ▼
┌─────────────────────┐
│  NotebookLM Skill   │  Auto-activates based on context
│  (SKILL.md)         │  Guides Claude on when/how to use the CLI
└────────┬────────────┘
         │
         ▼
┌─────────────────────┐
│  notebooklm CLI     │  Installed globally via pipx
│  (notebooklm-py)    │  Handles auth, API calls, downloads
└────────┬────────────┘
         │
         ▼
┌─────────────────────┐
│  Google NotebookLM  │  Knowledge indexing, AI generation,
│  (Cloud)            │  RAG Q&A, artifact creation
└─────────────────────┘
```

**Data flow:**
1. You talk to Claude naturally about your project
2. The skill recognizes when NotebookLM can help
3. Claude runs CLI commands to interact with NotebookLM
4. Results come back as local files or terminal output
5. Your project knowledge grows over time

---

## Limitations

- **Unofficial API**: `notebooklm-py` uses undocumented Google APIs that may change without warning
- **Authentication**: Requires browser-based Google login (no service account support)
- **Quota**: Artifact generation consumes Google API quota — the skill always confirms before generating
- **Processing Time**: Sources need time to index; audio/video generation can take several minutes
- **Cinematic Video**: Requires Google AI Ultra subscription

---

## Credits

- [`notebooklm-py`](https://github.com/teng-lin/notebooklm-py) by Teng Lin — the CLI powering this skill
- [Google NotebookLM](https://notebooklm.google.com/) — the underlying AI platform

## License

MIT License. See [LICENSE](LICENSE) for details.
