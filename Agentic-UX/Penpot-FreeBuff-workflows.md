
# Overviews:
Its a complete, end-to-end playbook—updated to integrate Freebuff Cloud, Penpot Remote MCP, GitHub auto-sync, MANIFEST.md, and Plan/Code mode switching inside a tight context window.


## Cloud UX-to-Code Workflow (Freebuff + Penpot MCP + GitHub)

A stateless, low-context workflow to go from a rough app idea to full Penpot UX designs and production code without losing state across ephemeral cloud sessions.

###  Phase 0: Cloud & MCP Environment Setup (One-Time)

1. Create a Private GitHub Repo: Initialize with a blank README.md and a .gitignore so a main branch exists immediately.
2. Enable Penpot Remote MCP:
	• Open Penpot → Your Account → Integrations → MCP Server → Enable and copy your https://penpot.app URL (shown once; save it in a password manager).
	• Create a new Penpot design file, open File → MCP Server, and click Connect. Keep this browser tab pinned and open during UX sessions.
3. Connect Freebuff Cloud:
	• Open Freebuff → Cloud → Select your GitHub repository.
	• Add the Penpot Remote MCP URL in Freebuff's MCP settings (never hardcode your userToken in tracked repo files).
4. Populate README.md & .gitignore (New Chat #0 — Code Mode):
```text
Populate `README.md` and `.gitignore` for this repository, which houses an AI-assisted UX design workflow (using Penpot MCP + structured Markdown memory files) that will later expand into full app code:

1. `README.md`: Write a concise project overview with sections for **Project Purpose** (leave a `[TODO]` placeholder for my app description), **Workspace Structure** (explaining `AGENTS.md`, `SKILLS.md`, `spec.md`, `systemPatterns.md`, `MANIFEST.md`, `activeContext.md`, `plan.md`, `todo.md`, and `progress.md`), and **How to Run a Slice** (the fresh-chat loop). Keep it under 60 lines.

2. `.gitignore`: Add standard ignores for OS files (`.DS_Store`, `Thumbs.db`), editors (`.vscode/`, `.idea/`), environment/secret files (`.env`, `.env.*`, `*.pem`, `*.key`), local logs, and `node_modules/` / `dist/` / `build/`.
Commit and push both files to `origin main`.
```


### Phase 1: Scaffold the UX Memory Bank (Stateless Sessions)

Rule: Start a brand-new chat for every step below so the context window stays near 0%.

#### Step 1: Generate AGENTS.md & SKILLS.md

• Mode: Code Mode | Session: New Chat #1


```md
I am starting a UX design project for [insert 2-sentence app idea] targeting [mobile/web] using Penpot MCP. Create two concise, token-efficient Markdown files:

1. `AGENTS.md`: Global rules enforcing a low-context workflow (never read the whole repo, verify the target Penpot File ID before write calls, update state files after every task, and push to GitHub on handoff).

2. `SKILLS.md`: Reusable step-by-step procedures for `OOUX_Modeling`, `Penpot_AutoLayout`, and `Edge_State_Checklist` (Empty, Loading, Error, Overflow).
Keep both files under 60 lines each. Commit and push to `origin main`.
```


#### Step 2: Generate spec.md & systemPatterns.md

• Mode: Plan Mode → Code Mode | Session: New Chat #2 (Load AGENTS.md)

```md
Read `AGENTS.md`. Based on this project idea: [insert detailed idea, core features, and target users], first propose the architecture in **Plan Mode**. Once I approve, switch to **Code Mode** and generate two files:
1. `spec.md`: Define MVP scope, core user roles, 3–5 primary user flows, and core OOUX data objects with their attributes and actions.
2. `systemPatterns.md`: Define UX architecture—navigation pattern (e.g., bottom tab bar vs. drawer), viewport dimensions, spacing/grid rules, typography scale, color tokens, and standard component states.
Keep both strictly structured with tables and bullet lists. Commit and push to `origin main`.
```

#### Step 3: Generate plan.md, todo.md, progress.md, MANIFEST.md & activeContext.md

• Mode: Plan Mode → Code Mode | Session: New Chat #3 (Load AGENTS.md, spec.md)
```md
Read `AGENTS.md` and `spec.md`. Break the UX design work into small, vertical slices (e.g., Slice 1: Penpot Pages & Design Tokens, Slice 2: Core Atomic & OOUX Components, Slice 3: Primary Flow Screens + Edge States). Plan the slices in **Plan Mode** first; once approved, switch to **Code Mode** and generate five ultra-concise files:
1. `plan.md`: High-level phases and slice dependencies.
2. `todo.md`: Granular, checkable tasks (`- [ ]`) ordered by slice.
3. `progress.md`: Initialize a blank log table (`| Date | Slice | Completed | Next |`).
4. `MANIFEST.md`: Initialize an empty asset registry with three tables:
   - `## 1. Penpot File & Pages` (`| Name | Type | Penpot UUID | Notes |`)
   - `## 2. Reusable Components` (`| Component | Penpot Component UUID | Code Path | Status |`)
   - `## 3. Screen Boards` (`| Screen / State | Penpot Board UUID | Canvas X, Y | App Route | Status |`)
5. `activeContext.md`: Set immediate focus to Slice 1 (under 25 lines), listing only the goal, initial canvas cursor (`x: 0, y: 0`), and instructions to inspect/register the open Penpot file first.
Commit and push all files to `origin main`.
```

#### Step 4: Generate design-slice.prompt.md & handoff.prompt.md

• Mode: Code Mode | Session: New Chat #4 (Load AGENTS.md, SKILLS.md)

```md
Read `AGENTS.md` and `SKILLS.md`. Create two concise, token-efficient reusable prompt files in our prompts folder: `design-slice.prompt.md` and `handoff.prompt.md`.

1. `design-slice.prompt.md`:
Write a prompt instructing the agent to execute one vertical UX slice on Penpot using this sequence:
- **Context Loading:** Read `AGENTS.md`, `activeContext.md`, and `systemPatterns.md`. Read ONLY the active slice section in `todo.md`. Do NOT read the full `MANIFEST.md` unless a needed Component or Page UUID is missing from `activeContext.md`.
- **Plan Mode (Stop for Approval):** List the exact Penpot frames, reusable Component IDs, X/Y coordinates, auto-layout rules (`systemPatterns.md`), and required edge states (`SKILLS.md`) for this slice. Pause and ask for user approval before executing any MCP write calls.
- **Code Mode (Execute):** Verify the target Penpot File ID first so the wrong tab is never edited. Build the slice via Penpot MCP using existing Component IDs instead of redrawing elements. End by listing all newly created Penpot UUIDs and their X/Y coordinates.

2. `handoff.prompt.md`:
Write a prompt instructing the agent to wrap up the session in **Code Mode** using this sequence:
- **Update Tracking:** Check off completed tasks in `todo.md` and append a single-row summary to `progress.md`.
- **Append `MANIFEST.md`:** Add any newly created Penpot File, Page, Component, or Screen Board UUIDs (along with canvas X/Y coordinates and status) to the matching tables in `MANIFEST.md`.
- **Overwrite `activeContext.md` (Under 30 Lines):** Completely replace `activeContext.md` with ONLY the next slice's goal from `todo.md`, the target Penpot File/Page UUID, the updated X/Y canvas cursor, and the 2–4 specific Component/Board UUIDs copied from `MANIFEST.md` needed for the next session.
- **GitHub Sync:** Run `git add . && git commit -m "chore(ux): complete [Slice Name]" && git push origin main` in the terminal and confirm the push succeeded.

Keep both generated `.prompt.md` files under 45 lines each. Commit and push to `origin main`.
```

## Phase 2: Daily UX Execution Loop (Penpot MCP)

Repeat this loop for every slice in todo.md:
1. Ensure your Penpot tab is open and File → MCP Server shows Connected.
2. Open Freebuff Cloud → Run git pull → Start a brand-new chat.
3. Trigger /design-slice (or @design-slice.prompt.md) → Review the agent's Plan Mode layout/coordinates → Approve and let it build in Code Mode.
4. Trigger /handoff (or @handoff.prompt.md) → Agent updates todo.md, progress.md, MANIFEST.md, overwrites activeContext.md, and pushes to GitHub.
5. Close the chat.


## Phase 3: Transition from UX Design to Code (Same Repo)

Once all UX slices in Penpot are complete, stay in the same repository so your coding agent inherits spec.md, systemPatterns.md, and MANIFEST.md.

### Step 1: Archive UX Tracking Files

Move your finished UX plan.md, todo.md, and progress.md into docs/ux/ so they no longer consume context. Keep MANIFEST.md at the root—it already holds every Penpot Component and Board UUID!

### Step 2: Update AGENTS.md & SKILLS.md for Engineering

• Mode: Code Mode | Session: New Chat #1 (Load AGENTS.md, SKILLS.md)

```md
The UX design phase in Penpot is complete. Update `AGENTS.md` and `SKILLS.md` for the **code implementation phase** using [insert tech stack, e.g., React Native / Next.js / Flutter].
1. In `AGENTS.md`: Keep our low-context and GitHub push-on-handoff rules. Add rules to always inspect target Penpot Board UUIDs via MCP before coding UI, reuse existing components listed in `MANIFEST.md`, and run type-checks/linters after each slice.
2. In `SKILLS.md`: Replace Penpot creation skills with `Penpot_To_Code_Inspection`, `Component_Implementation`, and `Edge_State_Wiring` (loading, empty, error states).
Keep both files under 70 lines each.
```


### Step 3: Append Technical Architecture to systemPatterns.md

• Mode: Plan Mode → Code Mode | Session: New Chat #2 (Load AGENTS.md, spec.md, systemPatterns.md)

```md
Read `AGENTS.md`, `spec.md`, and `systemPatterns.md`. In **Plan Mode**, propose the technical architecture to implement our UX patterns: folder structure, routing setup, state management for our OOUX objects, and how Penpot design tokens map to code variables. Once approved, switch to **Code Mode** and append a concise `## Technical Architecture` section to `systemPatterns.md`.
```

### Step 4: Generate Fresh Code plan.md, todo.md, progress.md & activeContext.md

• Mode: Plan Mode → Code Mode | Session: New Chat #3 (Load AGENTS.md, spec.md, systemPatterns.md, MANIFEST.md)

```md
Read the loaded files. Break the code implementation into vertical slices mirroring our UX (e.g., Slice 1: Project Scaffold & Design Tokens, Slice 2: Core UI Components, Slice 3: Feature Flow A + Edge States). Plan in **Plan Mode** first; once approved, switch to **Code Mode** and generate fresh versions of:
1. `plan.md`: Implementation phases and dependencies.
2. `todo.md`: Checkable coding tasks referencing exact Penpot Component/Board UUIDs from `MANIFEST.md`.
3. `progress.md`: Blank log table (`| Date | Slice | Built | Verified |`).
4. `activeContext.md`: Set focus to Slice 1 (under 30 lines), listing only target files and Penpot UUIDs needed right now.
```

### Step 5: Create code-slice.prompt.md & Update handoff.prompt.md

• Mode: Code Mode | Session: New Chat #4 (Load AGENTS.md, SKILLS.md)

```md
Create `code-slice.prompt.md` and update `handoff.prompt.md` for coding:
- `code-slice.prompt.md`: Instruct the agent to read `AGENTS.md`, `activeContext.md`, and `systemPatterns.md`, inspect the active Penpot Board UUID via MCP to verify exact spacing/copy/states, plan file changes in **Plan Mode**, and write + lint/type-check the code in **Code Mode**.
- `handoff.prompt.md`: Check off `todo.md`, append a 1-row summary to `progress.md`, update the `Code Path` and `Status` (`Coded`) columns in `MANIFEST.md`, overwrite `activeContext.md` for the next slice, and run `git add . && git commit -m "feat(ui): complete [Slice Name]" && git push origin main`.
```



#### Maintenance Rules (Preventing Context Bloat)

• Static Rules (AGENTS.md, SKILLS.md, *.prompt.md): Edit directly only when a workflow rule needs adjusting.
• Source of Truth (spec.md, systemPatterns.md): Load only the single target file when scope or patterns change; patch only the affected section.
• Registry (MANIFEST.md): Never overwrite; only append new rows or update the Code Path / Status columns during handoff.
• Working Memory (activeContext.md): Completely overwrite every handoff; keep strictly under 30 lines.
• History (progress.md): Once it exceeds ~40 rows, archive older rows into docs/progress-archive.md.

