---
name: notebooklm
description: "Integrate Google NotebookLM for project knowledge management, AI content generation, and roadmap/task tracking. Auto-activates when users work with knowledge bases, need generated deliverables (slides, reports, podcasts, quizzes), or manage project progress and roadmaps."
license: Complete terms in LICENSE
---

This skill enables Claude Code to use Google NotebookLM as a persistent project companion — a knowledge base, content engine, and project tracker powered by `notebooklm-py` CLI.

**Prerequisite**: The `notebooklm` CLI must be installed globally (`pipx install notebooklm-py`) and authenticated (`notebooklm login`). Always set `PYTHONIOENCODING=utf-8` before CLI calls on Windows.

## Critical: Claude Code Compatibility

### Commands You Must NEVER Run via Bash
The following command requires interactive stdin and a GUI browser — it will **hang indefinitely** if run via the Bash tool:

```
notebooklm login
```

**Why**: `login` launches a visible Chromium browser for Google OAuth and blocks on `input()` waiting for the user to press Enter. Claude Code's Bash tool cannot provide interactive stdin or interact with GUI windows.

**What to do instead**: If authentication is missing or expired, instruct the user to run it themselves:
> Your NotebookLM session is not authenticated. Please run this in your terminal:
> `! notebooklm login`
> Then try your request again.

### Detecting Auth Failures
If any CLI command returns an authentication error (e.g., "Not authenticated", "Login required", "401", "session expired"), do NOT attempt to run `notebooklm login`. Instead, tell the user to authenticate manually as described above.

### Destructive Commands Require `-y` Flag
Commands with delete/remove confirmations use `click.confirm()` which also blocks on stdin. Always append `--yes` or `-y` to bypass the interactive prompt:

```bash
notebooklm delete <notebook-id> --yes
notebooklm source delete <source-id> --yes
notebooklm note delete <note-id> --yes
notebooklm artifact delete <artifact-id> --yes
notebooklm share remove <email> --yes
```

### Long-Running Commands
Generation commands (`generate audio`, `generate video`, `generate cinematic-video`) and `artifact wait` can take several minutes. Use `timeout: 300000` (5 min) or higher with the Bash tool, or prefer `artifact poll` for checking status without blocking.

## When to Activate

Automatically consider using this skill when any of the following contexts are detected:

### Knowledge Management Triggers
- User mentions "knowledge base", "research", "sources", "context gathering"
- User wants to aggregate documents, URLs, PDFs, or YouTube videos for reference
- User asks "what do my sources say about...", "summarize my docs", "brief me on..."
- User adds documentation, specs, or reference materials to a project
- User says "add this to notebook", "save this for reference", "track this source"

### Content Generation Triggers
- User needs a **presentation**: "slides", "deck", "present to client", "stakeholder meeting"
- User needs an **audio summary**: "podcast", "audio overview", "explain this to me verbally"
- User needs a **report**: "briefing doc", "write-up", "blog post", "study guide", "executive summary"
- User needs **training materials**: "quiz", "flashcards", "onboarding", "training"
- User needs **visual artifacts**: "mind map", "infographic", "visual overview", "diagram"
- User needs **data extraction**: "data table", "structured data", "extract into table"
- User needs **video content**: "video explainer", "video summary"

### Project Tracking Triggers
- User mentions "roadmap", "milestone", "phase", "sprint"
- User says "update progress", "track this task", "log this decision"
- User asks "what's the status", "where are we", "progress report"
- User mentions "meeting notes", "action items", "blockers", "retrospective"
- User says "share update with team", "stakeholder update"
- User completes a milestone or phase and needs to record it
- User starts a new project and needs to set up tracking

## Core Concepts

### Notebook = Project
Each project gets one NotebookLM notebook. It serves as the single source of truth containing:
- **Sources**: External documents, URLs, PDFs, videos feeding the knowledge base
- **Notes**: Internal records — roadmaps, progress logs, decision logs, task lists
- **Artifacts**: Generated content — slides, reports, audio, quizzes, etc.
- **Chat**: RAG-powered Q&A grounded in all sources

### Notes as Project Management Records
NotebookLM notes are the backbone for tracking. Use structured note naming:
- `[ROADMAP] Project Name` — master roadmap with phases and milestones
- `[PROGRESS] YYYY-MM-DD` — timestamped progress entries
- `[DECISION] Topic` — decision records with context and rationale
- `[TASKS] Sprint/Phase Name` — task lists with status markers
- `[MEETING] YYYY-MM-DD Topic` — meeting notes and action items
- `[BLOCKER] Description` — tracked blockers with status
- `[RETRO] Sprint/Phase Name` — retrospective notes

## CLI Reference

All commands use: `set PYTHONIOENCODING=utf-8 && notebooklm <command>`

### Session Management
```bash
notebooklm login                          # ⚠️ USER ONLY — never run via Bash (interactive)
notebooklm list                           # List all notebooks
notebooklm use <notebook-id>              # Set active notebook (supports partial IDs)
notebooklm status                         # Show current context
notebooklm create "Project Name"          # Create new notebook
notebooklm delete <notebook-id> --yes     # Delete notebook (--yes required in Claude Code)
notebooklm rename <notebook-id> "New Name" # Rename notebook
```

### Source Management
```bash
notebooklm source add <url>                        # Add URL (web page or YouTube)
notebooklm source add --file <path>                # Add PDF, DOCX, MD, CSV, image
notebooklm source add --text "content" --title "T" # Add plain text
notebooklm source add-drive <file-id> --title "T"  # Add Google Drive file
notebooklm source list                             # List all sources
notebooklm source get <source-id>                  # Get source details
notebooklm source fulltext <source-id>             # Get indexed text content
notebooklm source delete <source-id> --yes          # Remove source (--yes required)
notebooklm source refresh <source-id>              # Refresh URL/Drive source
notebooklm source stale                            # Find sources needing refresh
```

### Chat (RAG Q&A)
```bash
notebooklm ask "question"                          # Ask grounded in all sources
notebooklm ask "question" --source <id>            # Ask about specific source(s)
notebooklm history                                 # View conversation history
notebooklm configure --mode learning-guide         # Set chat mode
```

### Content Generation
```bash
# Reports
notebooklm generate report                                    # Briefing doc (default)
notebooklm generate report --format study-guide               # Study guide
notebooklm generate report --format blog-post                 # Blog post
notebooklm generate report --format custom --prompt "..."     # Custom format

# Presentations
notebooklm generate slide-deck                                # Detailed deck
notebooklm generate slide-deck --format presenter             # Presenter slides
notebooklm generate slide-deck --instructions "focus on..."   # With guidance

# Audio & Video
notebooklm generate audio                                     # Podcast overview
notebooklm generate audio --format deep-dive                  # Deep dive discussion
notebooklm generate audio --format debate                     # Debate format
notebooklm generate video                                     # Video explainer
notebooklm generate cinematic-video                           # Veo 3 cinematic (AI Ultra)

# Learning Materials
notebooklm generate quiz                                      # Standard quiz
notebooklm generate quiz --difficulty hard --quantity more     # Hard, more questions
notebooklm generate flashcards                                # Flashcard set

# Visual & Data
notebooklm generate infographic                               # Auto-style infographic
notebooklm generate infographic --style professional          # Professional style
notebooklm generate mind-map                                  # Mind map (returns JSON)
notebooklm generate data-table                                # Structured data table
```

### Artifact Management & Download
```bash
notebooklm artifact list                           # List all generated artifacts
notebooklm artifact get <artifact-id>              # Get artifact details
notebooklm artifact poll <task-id>                 # Poll generation status
notebooklm artifact wait <task-id>                 # Wait until complete

# Downloads
notebooklm download audio -o ./output.wav          # Download audio
notebooklm download video -o ./output.mp4          # Download video
notebooklm download report -o ./report.pdf         # Download report (pdf/docx)
notebooklm download slide-deck -o ./deck.pdf       # Download slides as PDF
notebooklm download quiz -o ./quiz.html            # Interactive HTML quiz
notebooklm download flashcards -o ./cards.html     # Interactive HTML flashcards
notebooklm download infographic -o ./info.png      # Download infographic
notebooklm download data-table -o ./data.csv       # Download as CSV
```

### Notes Management
```bash
notebooklm note list                               # List all notes
notebooklm note create --title "Title" --content "..." # Create note
notebooklm note get <note-id>                      # Read note content
notebooklm note save --title "Title"               # Save chat as note
notebooklm note delete <note-id> --yes             # Delete note (--yes required)
```

### Sharing
```bash
notebooklm share status                            # View sharing settings
notebooklm share public --enable                   # Enable public link
notebooklm share add <email> --permission editor   # Share with user
notebooklm share remove <email> --yes              # Revoke access (--yes required)
```

### Research
```bash
notebooklm research start "query" --source web     # Web research
notebooklm research start "query" --source drive   # Drive research
notebooklm research status                         # Check research progress
```

## Workflow Patterns

### 1. New Project Setup

When a user starts a new project or mentions setting up a knowledge base:

1. Create a notebook named after the project
2. Add relevant sources (project docs, reference URLs, specs, PDFs)
3. Wait for sources to process
4. Create initial structured notes:
   - `[ROADMAP]` with planned phases/milestones
   - `[TASKS]` with initial task breakdown
5. Confirm setup with the user

```bash
notebooklm create "Project Alpha"
notebooklm use <id>
notebooklm source add "https://project-spec-url.com"
notebooklm source add --file ./docs/architecture.pdf
notebooklm note create --title "[ROADMAP] Project Alpha" --content "## Phase 1: Foundation\n- [ ] Task A\n- [ ] Task B\n\n## Phase 2: Core Features\n..."
notebooklm note create --title "[TASKS] Phase 1" --content "## Active Tasks\n- [ ] Task A — assigned: @dev1\n- [ ] Task B — assigned: @dev2"
```

### 2. Progress Tracking

When a user completes work, hits a milestone, or needs to log progress:

1. Read the current `[ROADMAP]` note to understand context
2. Create a `[PROGRESS]` entry with what was accomplished
3. Update the `[ROADMAP]` note marking completed items
4. Update `[TASKS]` note with current status
5. If milestone complete, note it and suggest generating a report

Progress note format:
```markdown
## Progress Update — YYYY-MM-DD

### Completed
- Implemented user authentication module
- Fixed database connection pooling issue

### In Progress
- API rate limiting (70% complete)

### Blockers
- Waiting on third-party API credentials

### Next Steps
- Complete rate limiting
- Begin integration testing
```

### 3. Roadmap Management

When a user mentions roadmap, milestones, or phase planning:

1. Check if `[ROADMAP]` note exists; create if not
2. Use structured format with phases, milestones, dates, and status markers
3. Update status markers as work progresses:
   - `[ ]` planned
   - `[~]` in progress
   - `[x]` completed
   - `[!]` blocked

Roadmap note format:
```markdown
## Project Roadmap

### Phase 1: Foundation (Target: 2026-04-01)
- [x] Project setup and scaffolding
- [x] Database schema design
- [~] Authentication system
- [ ] Core API endpoints

### Phase 2: Core Features (Target: 2026-05-01)
- [ ] User dashboard
- [ ] Notification system
- [ ] Search functionality

### Milestones
| Milestone | Target Date | Status |
|-----------|-------------|--------|
| MVP Ready | 2026-04-15 | In Progress |
| Beta Launch | 2026-05-15 | Planned |
| GA Release | 2026-06-01 | Planned |
```

### 4. Decision Logging

When the user makes an architectural or project decision:

```bash
notebooklm note create --title "[DECISION] Auth Strategy" --content "## Decision: Use JWT with refresh tokens\n\n### Context\nNeed stateless auth for microservices...\n\n### Options Considered\n1. Session-based — rejected (stateful)\n2. JWT only — rejected (no revocation)\n3. JWT + refresh tokens — selected\n\n### Rationale\nBalances statelessness with token rotation...\n\n### Consequences\n- Need token refresh endpoint\n- Need secure cookie storage for refresh tokens"
```

### 5. Meeting Notes & Action Items

When the user mentions meetings, discussions, or action items:

```bash
notebooklm note create --title "[MEETING] 2026-03-20 Sprint Planning" --content "## Attendees\n- Alice, Bob, Charlie\n\n## Discussion\n- Reviewed Phase 1 progress\n- Decided to prioritize search over notifications\n\n## Action Items\n- [ ] @alice — Complete auth module by 03/25\n- [ ] @bob — Draft search API spec by 03/22\n- [ ] @charlie — Set up staging environment by 03/24\n\n## Decisions\n- Search moved to Phase 1 (was Phase 2)"
```

### 6. Generating Deliverables

When the user needs to produce content from project knowledge:

**Stakeholder presentation:**
```bash
notebooklm generate slide-deck --instructions "Focus on Phase 1 achievements and Phase 2 roadmap. Include metrics and timeline."
```

**Progress report for management:**
```bash
notebooklm generate report --format custom --prompt "Generate an executive progress report covering completed milestones, current status, risks, and next steps."
```

**Team onboarding package:**
```bash
notebooklm generate report --format study-guide
notebooklm generate flashcards
notebooklm generate quiz --difficulty medium
```

**Audio briefing for async stakeholders:**
```bash
notebooklm generate audio --format brief --instructions "Summarize project status and key decisions from the last two weeks"
```

**Architecture visualization:**
```bash
notebooklm generate mind-map
notebooklm generate infographic --style professional --instructions "Show system architecture and component relationships"
```

### 7. Retrospectives

When a phase or sprint completes:

1. Create a `[RETRO]` note capturing what went well/poorly
2. Use chat to analyze patterns across progress notes
3. Generate a report summarizing the phase
4. Update roadmap with lessons learned

```bash
notebooklm ask "Based on all progress updates and blocker notes from Phase 1, what were our biggest challenges and what patterns do you see?"
notebooklm note create --title "[RETRO] Phase 1" --content "## What Went Well\n...\n## What Didn't\n...\n## Action Items for Phase 2\n..."
notebooklm generate report --format custom --prompt "Write a retrospective report for Phase 1 including timeline analysis, blocker patterns, and recommendations for Phase 2"
```

### 8. Querying Project Knowledge

When the user asks questions about the project:

```bash
# Ask about project status
notebooklm ask "What is the current status of the authentication module?"

# Ask about decisions
notebooklm ask "What authentication strategy did we decide on and why?"

# Ask about blockers
notebooklm ask "List all blockers we've encountered and their resolutions"

# Cross-reference sources
notebooklm ask "How does our architecture compare to the patterns described in the reference docs?"

# Historical context
notebooklm ask "Summarize all progress updates from the last month"
```

## Behavioral Guidelines

### Always Do
- Set `PYTHONIOENCODING=utf-8` before every CLI call on Windows
- Use `notebooklm use <id>` to set context before operations (supports partial ID matching)
- Wait for source processing to complete before querying or generating
- Use structured note naming conventions (`[TYPE] Description`)
- Suggest relevant content generation when deliverables could help
- Keep roadmap and task notes up to date as work progresses
- Use timestamps in progress notes for chronological tracking

### Never Do
- Run `notebooklm login` via Bash — it hangs (requires interactive browser + stdin)
- Run delete/remove commands without the `--yes` / `-y` flag — they hang on confirmation prompts
- Generate artifacts without confirming with the user first (they consume Google API quota)
- Delete notebooks or sources without explicit user permission
- Assume a notebook exists — always check with `notebooklm list` first
- Create duplicate notebooks for the same project
- Store sensitive credentials, API keys, or passwords in notes or sources

### Smart Defaults
- When creating a project notebook, offer to add the project's README, docs folder, or key URLs
- When a milestone completes, suggest generating a progress report
- When the user mentions a meeting, offer to create a meeting note
- When the user asks "where are we", query the roadmap and recent progress notes
- When the user finishes a sprint/phase, suggest a retrospective
- When sharing is needed, suggest public link or user-specific sharing based on context

### Integration with Development Workflow
- After implementing a feature, offer to update the roadmap and create a progress entry
- After resolving a bug, offer to update any related blocker notes
- After a code review, offer to log decisions made
- Before starting new work, check the roadmap and task notes for context
- When the user asks to onboard someone, generate training materials from project sources
