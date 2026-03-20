# NotebookLM Skill for Claude Code

A Claude Code skill that integrates [Google NotebookLM](https://notebooklm.google.com/) into your development workflow via the [`notebooklm-py`](https://github.com/teng-lin/notebooklm-py) CLI.

## What It Does

Claude automatically uses this skill when it detects relevant context — no slash command needed. It turns NotebookLM into three things for your project:

### 1. Knowledge Base
Feed your project docs, URLs, PDFs, and YouTube videos into a NotebookLM notebook. Ask questions grounded in your actual sources (RAG-style).

```
"Add the API docs and architecture PDF to the project notebook"
"What do our sources say about rate limiting best practices?"
"Summarize the key decisions from all our meeting notes"
```

### 2. Content Engine
Generate deliverables directly from your project knowledge:

| Content Type | Use Case |
|---|---|
| **Slide Deck** | Client presentations, sprint reviews |
| **Report** | Briefing docs, executive summaries, blog posts |
| **Audio** | Podcast-style overviews for async stakeholders |
| **Video** | Visual explainers and walkthroughs |
| **Quiz & Flashcards** | Team onboarding and training |
| **Mind Map** | Architecture visualization |
| **Infographic** | Visual project summaries |
| **Data Table** | Structured data extraction |

```
"Create a slide deck for the client meeting Thursday"
"Generate a study guide for new team members"
"Make an audio summary of this week's progress"
```

### 3. Project Tracker
Track roadmaps, milestones, tasks, decisions, and progress as structured notes:

```
"Update the roadmap — Phase 1 auth module is complete"
"Log today's progress on the API integration"
"Create meeting notes for the sprint planning session"
"What blockers have we hit this month?"
"Generate a retrospective report for Phase 1"
```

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
playwright install chromium
```

### 2. Authenticate

```bash
notebooklm login
```

A browser opens — sign into your Google account, wait for the NotebookLM homepage, then press Enter.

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

## Usage Examples

### Start a New Project
```
"Set up a NotebookLM notebook for Project Alpha and add the spec doc"
```
Claude creates the notebook, adds sources, and sets up roadmap/task tracking notes.

### During Development
```
"I just finished the auth module — update the project tracker"
"We decided to use PostgreSQL over MongoDB, log this decision"
"Add this API reference to our knowledge base: https://docs.example.com/api"
```

### Generate Deliverables
```
"We have a client demo Friday, create a slide deck"
"Generate a progress report for the stakeholder meeting"
"Create onboarding materials for the new developer joining Monday"
"Give me a podcast-style summary of the project architecture"
```

### Query Project Knowledge
```
"What authentication strategy did we decide on?"
"Show me all blockers from the last two weeks"
"How does our API design compare to the reference docs?"
```

## How Auto-Activation Works

The skill activates automatically when Claude detects:

- **Knowledge keywords**: research, sources, knowledge base, documentation, reference
- **Content keywords**: slides, presentation, report, podcast, quiz, flashcards, infographic
- **Tracking keywords**: roadmap, milestone, progress, sprint, retrospective, decision log
- **Action keywords**: add to notebook, track this, update progress, generate report

No `/notebooklm` command is needed — just describe what you need naturally.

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

## Windows Users

If you see Unicode encoding errors, set this environment variable:

```bash
set PYTHONIOENCODING=utf-8
```

The skill handles this automatically in CLI calls.

## Limitations

- **Unofficial API**: `notebooklm-py` uses undocumented Google APIs that may change
- **Authentication**: Requires browser-based Google login (no service account support)
- **Quota**: Artifact generation consumes Google API quota — the skill always confirms before generating
- **Processing Time**: Sources need time to index; audio/video generation can take minutes

## Credits

- [`notebooklm-py`](https://github.com/teng-lin/notebooklm-py) by Teng Lin — the CLI that powers this skill
- [Google NotebookLM](https://notebooklm.google.com/) — the underlying AI platform

## License

MIT License. See [LICENSE](LICENSE) for details.
