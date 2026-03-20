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
