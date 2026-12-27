# Overviews:
This markdown file contains steep by steep instruction for Developping a full functional UX design from sratch to final design using Agentic AI workflows in a modular and extentdabel fashion. This docs includes (but not limited to)

- Connecting Agent with UX design software (Penpot) through MCP

- Generating all the Agentic instruction files, ie, 
1. 1st level: AGENTS.md, SKILLS.md, 
2. 2nd-level: spec.md, systemPattern.md, 
3. 3rd-level: plan.md, todo.md, progress.md, MANIFEST.md, activeContext.md, 
4: 4th-level: `*.prompt.md` (for ux, `design-slice.prompt.md`), handoff.prompt.md

- Explaining what all the agentic instruction file do, why and what it solves

- Generating the actual design in a modular fashion on the UX design tool.

- All including sample prompts and sample contents of each agentic files for better understanding.


# Explanation of all Agentic markdown files (static, dynamic/updating, sequences):

- `*.prompt.md` files are the engine starter (once previous md files are all set), it only act as the execution trigger, not the complete blueprint. Blueprint are mostly laid out in other markdown files.

- `MANIFEST.md` is the project's permanent Index map. Ie, when working for UX in Penpot, it will store every asset, ID or files created across the whole project. This file will be appended/patched as new assets are created/edited. Managed by `handoff.prompt.md`.

- `activeContext.md` is the temporary RAM for the single task doing right now. This file will be overwritten completely every new session.


# Generating all agentic files from the beginning:  


### Step 1: Generate `AGENTS.md` and `SKILLS.md`.

```md
I am starting a UX design project for [insert 2-sentence app idea] targeting [mobile/web] using [e.g., Penpot / Figma]. Create two concise, token-efficient Markdown files:

1. AGENTS.md: Global rules enforcing a low-context workflow (never read the whole repo, always update state files after a task, use concise bullet points).
2. SKILLS.md: Reusable step-by-step procedures for OOUX_Modeling, Wireframe_Layout, and Edge_State_Checklist.
Keep both files under 60 lines each so they load cheaply into context.
```

### Step 2: Generate `spec.md` and `systemPattern.md`

```md
Read AGENTS.md. Based on this project idea: [insert detailed idea, core features, and target users], generate two files:

1. spec.md: Define the MVP scope, core user roles, 3–5 primary user flows, and core OOUX data objects with their attributes and actions.
2. systemPatterns.md: Define the UX architecture—navigation pattern (e.g., bottom tab bar vs. drawer), spacing/grid rules, typography scale, and standard component states (default, loading, empty, error).
Keep both strictly structured with Markdown tables and bullet lists. No fluff.
```

### Step 3: `plan.md`, `todo.md`, `MANIFEST.md`, 
`activeContext.md` & `progress.md` Generation (Start with 0% context)

```md
Read `AGENTS.md` and `spec.md`. Break the UX design work into small, vertical slices (e.g., Slice 1: Penpot File & Design Tokens, Slice 2: Core Atomic & OOUX Components, Slice 3: Primary Flow Screens + Edge States).

Generate five ultra-concise files:
1. `plan.md`: High-level phases and slice dependencies.
2. `todo.md`: Granular, checkable tasks (`- [ ]`) ordered by slice.
3. `progress.md`: Initialize a blank log table (`| Date | Slice | Completed | Next |`).
4. `MANIFEST.md`: Initialize an empty asset registry with three Markdown tables:
   - `## 1. Penpot File & Pages` (`| Name | Type | Penpot UUID | Notes |`)
   - `## 2. Reusable Components` (`| Component | Penpot Component UUID | Code Path | Status |`)
   - `## 3. Screen Boards` (`| Screen / State | Penpot Board UUID | Canvas X, Y | App Route | Status |`)
5. `activeContext.md`: Set immediate focus to Slice 1 (under 25 lines), listing only the goal, initial canvas cursor (`x: 0, y: 0`), and instructions to create the Penpot file/pages first.
```


### Step 4: Generating `design-slice.prompt.md` (executor prompt file) and `handoff.prompt.md` (task tracker prompt file)

```md
Read AGENTS.md and SKILLS.md. Create two concise, token-efficient reusable prompt files in our prompts folder: design-slice.prompt.md and handoff.prompt.md.

1. design-slice.prompt.md

Write a prompt instructing the agent to execute one vertical UX slice on Penpot using this exact sequence:
• Context Loading: Read AGENTS.md, activeContext.md, and systemPatterns.md. Read ONLY the current active slice section in todo.md. Do NOT read the full MANIFEST.md unless a needed Component or Page UUID is missing from activeContext.md.
• Plan Mode (Stop for Approval): List the exact Penpot frames, reusable Component IDs, X/Y coordinates, auto-layout rules (systemPatterns.md), and required edge states (SKILLS.md) for this slice. Pause and ask for user approval before executing any MCP write calls.
• Code Mode (Execute): Verify the target Penpot File ID first so the wrong tab is never edited. Build the slice via Penpot MCP using existing Component IDs instead of redrawing elements. End by listing all newly created Penpot UUIDs and their X/Y coordinates.

2. handoff.prompt.md

Write a prompt instructing the agent to wrap up the session in Code Mode using this exact sequence:
• Update Tracking: Check off completed tasks in todo.md and append a single-row summary to progress.md.
• Append MANIFEST.md: Add any newly created Penpot File, Page, Component, or Screen Board UUIDs (along with canvas X/Y coordinates and status) to the matching tables in MANIFEST.md.
• Overwrite activeContext.md (Under 30 Lines): Completely replace activeContext.md with ONLY the next slice's goal from todo.md, the target Penpot File/Page UUID, the updated X/Y canvas cursor, and the 2–4 specific Component/Board UUIDs copied from MANIFEST.md needed for the next session.
• GitHub Sync: Run git add . && git commit -m "chore(ux): complete [Slice Name]" && git push origin main in the terminal and confirm the push succeeded.
Keep both generated .prompt.md files under 45 lines each so they load cheaply into context.
```

### Final Execution:
- Start a brand new sessions with 0% context. (`/clear`)
- run `design-slice.prompt.md` to start a agentic session for a work (ux/code)
- run `handoff.prompt.md` to finish the session.

* use `/design-slice` & `/handoff` for easier execution (if the harness supports it). In chat `Follow the instructions in @design-slice.prompt.md` & `Follow the instructions in @handoff.prompt.md` to start and end a session.

# Plan and Code mode switching:




