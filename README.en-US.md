<p align="center"><img src="assets/series/banner.en-US.png" width="960" alt="Aquelity · Harnessing AI · Methodology Series"></p>

<h1 align="center"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/project-title.en-US.dark.svg"><img src="assets/project-title.en-US.svg" width="720" alt="Project Memory System"></picture></h1>

<p align="center"><strong>项目记忆体系</strong></p>

<p align="center">English | <a href="README.zh-CN.md">简体中文</a></p>

<p align="center">
  <img alt="Methodology 02" src="https://img.shields.io/badge/Methodology-02-7C3AED">
  <a href="Project-Memory-System-Methodology/VERSION.md"><img alt="Methodology version 1.0" src="https://img.shields.io/badge/Methodology%20Version-1.0-2563EB"></a>
  <a href="https://www.npmjs.com/package/@aquelity/methods"><img alt="Shared CLI version on npm" src="https://img.shields.io/npm/v/%40aquelity%2Fmethods?label=CLI&amp;logo=npm&amp;color=0F766E"></a>
  <a href="LICENSE"><img alt="Methodology license CC BY 4.0" src="https://img.shields.io/badge/Methodology%20License-CC%20BY%204.0-2563EB"></a>
  <a href="https://github.com/aquelity/AI-experience-system/blob/main/cli/LICENSE"><img alt="Shared CLI license Apache 2.0" src="https://img.shields.io/badge/CLI%20License-Apache--2.0-0F766E"></a>
  <a href="Project-Memory-System-Methodology/"><img alt="Chinese and English execution files" src="https://img.shields.io/badge/Languages-ZH--CN%20%7C%20EN--US-16A34A"></a>
  <img alt="Aquelity Harnessing AI Methodology Series" src="https://img.shields.io/badge/Series-Harnessing%20AI-EA580C">
</p>

<p align="center">Aquelity Harnessing AI Methodology Series · Methodology 02</p>

<p align="center"><strong>Methods for humans to operate, govern, and grow with AI.</strong></p>

<!-- AQUELITY:METHOD-PROFILE:EN-US:START -->
<p align="center"><img src="assets/method-profile.en-US.svg" width="840" alt="Project Memory System method profile: Automation 5, Generality 5, Setup ease 5, Maintenance ease 4, Scope of Effect 3. Estimated maintenance effort: AI 95%, human 5%. Primary decision-maker: AI-led."></p>

This profile describes project-local operation; [view profile details and scoring standards](#method-profile-and-scoring-standards).
<!-- AQUELITY:METHOD-PROFILE:EN-US:END -->

> Why does every new conversation start with explaining the project again?
>
> Why does AI keep suggesting an approach the project already rejected?
>
> After several rounds of changes, what governs now—and why was it chosen?
>
> Project Memory System separates what is currently true from how important decisions evolved, so later AI sessions can build on earlier work.


## Contents

- [3-Minute Start](#3-minute-start)
- [Who It Is For](#who-it-is-for)
- [Why This System](#why-this-system)
- [What Project Memory Looks Like](#what-project-memory-looks-like)
- [How It Differs from Common Approaches](#how-it-differs-from-common-approaches)
- [Already Have Automatic Memory? Why Add Project Memory System?](#already-have-automatic-memory-why-add-project-memory-system)
- [Highlights](#highlights)
- [Installation Options](#installation-options)
- [Usage](#usage)
- [Related Methodologies](#related-methodologies)
- [Boundaries](#boundaries)
- [Method Profile and Scoring Standards](#method-profile-and-scoring-standards)
- [Feedback and Contributions](#feedback-and-contributions)
- [License](#license)
- [About Aquelity](#about-aquelity)


## 3-Minute Start

### Option 1: Quick CLI installation

With Node.js 22 or later installed, run the command using npm's `npx`; no separate pnpm installation is needed. You can also use manual installation below:

```bash
npx @aquelity/methods@latest init project-memory-system --lang en-US
```

Follow the prompts to choose where to save your Aquelity methodologies and which project to onboard. The CLI saves the methodology package, copies the three-file template into the selected project, and merges usage rules and shared completion checks into its root `AGENTS.md`, preserving existing rules and memory.

If your Agent uses another instruction entry point, such as `CLAUDE.md`, also merge the supplied rules into that entry point. The CLI does not automatically configure every Agent tool. Existing projects still need the one-time initialization described below; installation does not reconstruct project history.

### Option 2: Manual installation

Keep existing project memory; do not overwrite it with empty templates.

![Three steps: copy the three-file template, merge Agent usage and completion-check rules, then start a new project or initialize an ongoing one.](assets/quick-start.en-US.png)

1. Download this repository and save [Project-Memory-System-Methodology](Project-Memory-System-Methodology/) locally.
2. Check the project root first. Copy the inner [project-memory-system](Project-Memory-System-Methodology/project-memory-system/) folder only if it is absent. If it already exists, preserve its files and use Scenario 2 to check for missing items; **never overwrite existing memory with empty templates**. Do not nest the outer methodology folder.
3. Merge the supplied [AGENTS.md](Project-Memory-System-Methodology/AGENTS.md) usage rules and completion check into your Agent's actual instruction entry point. Preserve existing instructions.

The onboarded project only needs this structure; the outer methodology package and its README, version, and license files stay outside the project's memory folder:

```text
your-project/
├─ AGENTS.md or another Agent rules entry point
└─ project-memory-system/
   ├─ 00_project-memory-index.md
   ├─ 00_PROJECT_CONTEXT.md
   └─ 00_CONVERSATION_MEMORY.md
```

New projects can start with empty templates. For an ongoing project, open [five-scenario-prompts-for-ai.md](Project-Memory-System-Methodology/five-scenario-prompts-for-ai.md) and copy the complete code block under “Scenario 2: Adopt memory in an ongoing project” to an AI authorized to read the relevant project materials. The same file also covers session handoff, decision changes, and phase closure. Do not overwrite existing memory with empty templates.

The three-minute estimate covers template and rule setup, not the time needed to review an ongoing project's materials.


## Who It Is For

If you use AI to develop a product, create content, conduct research, or carry out other continuing work, consider Project Memory System when any one of these situations applies:

- **The same work continues across multiple sessions.** After starting a new conversation or switching Agents or models, you want AI to find the project background and current conclusions without explaining everything from scratch.
- **The same question takes multiple rounds of discussion to settle.** You want to preserve not just the final choice, but the trade-offs, reasons for changes, and rejected approaches, so later work does not repeat the same arguments.
- **The same project evolves through multiple phases and iterations.** Goals, scope, approaches, and completion status keep changing. AI needs to distinguish what governs now, what is complete, what remains to be implemented, and why the project reached its current state.

“Project” is not limited to software development. It can be a book, a research effort, a product design, or a long-term operational plan. Individuals and teams can adapt the system to their own ways of working.

For a one-off question with no continuing background, decisions, or phase changes to preserve, there is no need to build this system.


## Why This System

As work with AI continues, what gets lost is not just information. It is the context behind the judgments.

Within one conversation, AI may understand your goals, resource limits, and carefully considered choices. As discussions progress, project phases change, or another session or tool takes over, it may see only scattered documents and the final output: what exists now, but not why another apparently reasonable approach was rejected.

You end up explaining the background again, rejecting the same suggestions, and checking whether AI is citing a current decision, an outdated plan, or a report's unverified claim.

Project Memory System separates those responsibilities: the index helps AI find the right material, current truth establishes what governs now, and decision history explains why. Memory stays with the project files, where it can be inspected, corrected, and used as evidence for the next collaboration.

It does not ask AI to remember everything forever. It keeps **important project judgments from existing only in one conversation**.

![Two information tracks: current truth preserves project context, current state, and effective decision B; decision history retains approach A, new evidence, and the trade-offs behind B, linking B back to the current conclusion. Rejected approaches and reasons survive the update. This is a fictional example.](assets/decision-evolution.en-US.png)


## What Project Memory Looks Like

### One index, two primary memories

The purpose is not to retain every conversation. It is to make the current project context and the reasoning behind important decisions easy to find.

![One index routes to current truth and decision history. The rulebook represents effective conclusions; the documentary player represents their evolution. Rejected-Approach Immunity lives in decision history.](assets/memory-structure.en-US.png)

| Document | Responsibility | Question it answers |
| -------- | -------------- | ------------------- |
| [00_project-memory-index.md](Project-Memory-System-Methodology/project-memory-system/00_project-memory-index.md) | Entry index, file responsibilities, and reading/maintenance rules | Where should AI start, when should memory change, and where does each item belong? |
| [00_PROJECT_CONTEXT.md](Project-Memory-System-Methodology/project-memory-system/00_PROJECT_CONTEXT.md) | Current project truth and effective conclusions | What are the current goals, boundaries, constraints, and decisions? |
| [00_CONVERSATION_MEMORY.md](Project-Memory-System-Methodology/project-memory-system/00_CONVERSATION_MEMORY.md) | Decision evolution and historical context | Why did the project move from A to B, and which approaches were rejected—and why? |

The index is a routing document, not a third long-form memory. The two memory documents keep current conclusions separate from their history.

### Defining Feature: Rejected-Approach Immunity

Repeated discussions often happen because a conclusion was preserved but its reasoning was not.

A project might reject an otherwise plausible approach because of cost, user experience, or a practical constraint. If a later AI session sees only the current choice, it may recommend that same rejected approach again.

Rejected-Approach Immunity connects rejected approaches and their reasons to the current decision. It gives AI the context needed to understand why an apparently reasonable suggestion is not new to the project.

The result is more than a list of choices: it preserves how the project arrived at them.

Here is a **fictional content-research project** showing what memory should retain. These are not decisions to prefill into your project:

| Location | Example content |
| -------- | --------------- |
| Entry index | `DEC-COLLAB-001`: give a summary first, then expand on request; link the current conclusion and full history. |
| Current truth | Default to a one-page summary: conclusions, evidence, and open questions. Expand when a full analysis is needed. |
| Decision history | The original approach produced a long report every time. During review, the owner found it hard to compare topics because details buried the key conclusions, and confirmed a summary-first approach. |
| Rejected-Approach Immunity list | Do not restore “full reports by default for every task” without new justification. Check the summary-first decision and its rejection reasons; ask the owner to reassess if the requirements change. |

A later AI knows not only to “be brief,” but **why, within what boundaries, and when to seek a new decision**. Rejected-Approach Immunity does not permanently forbid discussion; it prevents retracing old ground after the reasoning has been lost.


## How It Differs from Common Approaches

| Approach | What it is good at | What this system adds |
| -------- | ------------------ | --------------------- |
| AGENTS.md / Rules | Defines how AI should work and which rules it must follow | Keep only the reading triggers in standing rules. Store changing conclusions and their evolution separately, so the rules do not grow indefinitely. |
| README / project overview | Introduces a project and how to use it | Adds current boundaries, historical trade-offs, and reasons for rejecting approaches, aimed at future AI judgment. |
| Chat history / session summaries | Preserves discussions or helps a session continue | Distills still-effective conclusions and key changes instead of treating every conversation as long-term memory. |
| Agent Skills | Provides reusable methods and capabilities | Preserves the background and judgments of this particular project, rather than general capabilities. |
| Automatic memory / MCP | Provides ways to store and retrieve context; capabilities vary by tool | Provides inspectable content responsibilities, reading triggers, and maintenance rules without depending on a particular storage service. |

These approaches can work together. If the project already has a primary memory entry point, clarify responsibilities first; do not create two conflicting sources of truth.


## Already Have Automatic Memory? Why Add Project Memory System?

> I already use a cloud memory service such as Mem0 or Zep. WorkBuddy also organizes memory automatically, and my project has daily work records. If AI can already remember, why add three more files?

That is a fair question. [Mem0](https://docs.mem0.ai/platform/overview) offers managed memory extraction, storage, and retrieval. [Zep](https://www.getzep.com/product/agent-memory/) also tracks changing facts, distinguishes current from historical facts, and retains superseded records. WorkBuddy offers more than logs: it extracts memories and supports workspace-specific working memory; see its [memory documentation](https://www.codebuddy.cn/docs/workbuddy/From-Beginner-to-Expert-Guide/Function-Description/Memory) and [release notes](https://www.codebuddy.cn/docs/workbuddy/Changelog). **Persistence, change history, and memory that follows a project are not exclusive to this system.**

What we add is a ready-to-use **method for organizing and maintaining project memory**: which content is currently authoritative, which explains how a decision was reached or an approach rejected, when AI should read it, and how changes should be maintained. We are not claiming these services cannot do this. We provide the project rules without requiring you to adopt memory infrastructure and then design those rules yourself.

The useful question is: **once memory has been stored, can the next AI distinguish what governs now, why it was chosen, and which rejected approaches should not return without new justification?**

### What you do not want to repeat is often a trade-off, not a fact

Imagine a project that originally planned full automation for its first release. Cost and reliability concerns led to retaining a manual confirmation step. Later, the team explored automation again, but did not approve a change to the release scope.

Even if every discussion was saved, a new AI still needs to determine whether the latest exploration was a new approval or merely a discussion. Is manual confirmation still a valid boundary, or was it a temporary compromise?

If all that survives is “the first release is semi-automated,” AI may earnestly suggest: “For better efficiency, make it fully automated.” You have to explain the cost and reliability discussion again.

**You do not need another chat backup. You need to stop retelling judgments the project has already made.**

### We make this an explicit maintenance rule

The same decision has two linked locations:

- **Current truth** states that the first release still requires manual confirmation. Exploring automation did not change the scope. Approval is not recorded as implementation or acceptance.
- **Decision history** preserves why the project moved away from full automation, the constraints at the time, and the rejected approach, linked to the current conclusion.

**Rejected-Approach Immunity** asks the next AI to check the original rejection reasons before proposing full automation again. If cost, reliability, or goals really have changed, it can propose reassessment—not present a forgotten idea as a new discovery.

The entry index and Agent rules explain which tasks require this context and where to update lasting changes. The deliverable is not merely three named files: it includes how to read them, how to maintain them, and what must not be confused.

**We preserve not just the project's conclusions, but the trade-offs behind them—so the next AI can build on your judgment instead of pulling you through the same discussion again.**

### Keep your tools; do not record everything twice

Continue using existing tools to capture, retrieve, and organize information. Use this system specifically for the project's lasting conclusions and key decision evolution. Agree on responsibilities before adoption; do not create another competing “current truth.” No automatic two-way sync connector for Mem0, Zep, or WorkBuddy is included.

The rules use ordinary Markdown and do not depend on one memory service. When moving to another tool that can read the project files and follow the supplied rules, you can keep the same organization rather than design it again.

If your existing memory already clearly preserves current conclusions, rejection reasons, and change relationships—and later AI sessions maintain them consistently—you do not need a parallel directory just to adopt this system.

Take a recent important decision and ask the AI taking over: **“Which approach governs now? Why did we stop using the old one? What would need to change before reconsidering it?”** If you still have to explain from the beginning, that is the work Project Memory System aims to reduce.


## Highlights

- **Rejected-Approach Immunity**: preserve not just the choice, but why an approach was rejected and within which boundaries, reducing repeated discussions without new evidence.
- **One index, two primary memories**: maintain current truth and decision evolution separately. AI follows the task's reading route instead of loading everything by default.
- **Separate goals, facts, and verification**: approval is not completion; a report claiming completion is not automatic proof of acceptance.
- **Maintain on meaningful triggers**: update lasting conclusions, corrected decisions, or factual conflicts—not every routine event.
- **Local Markdown only**: onboarding requires one folder and Agent rules, not a database, cloud service, or manager.
- **Independent projects**: reuse the template, but keep each project's memory its own. No cross-project collection, merging, or shared baseline is required.


## Installation Options

### CLI setup

CLI setup requires Node.js 22 or later and uses npm's `npx` by default; no separate pnpm installation is needed. Manual setup is also available below. The command is the same as in “3-Minute Start”:

```bash
npx @aquelity/methods@latest init project-memory-system --lang en-US
```

Choose where to save the methodology and which project to onboard. The CLI saves the package, copies the three-file template, and merges rules and shared completion checks into the project-root `AGENTS.md`, preserving existing rules and memory. It does not automatically configure other instruction entry points such as `CLAUDE.md`.

An ongoing project still needs the complete code block under “Scenario 2: Adopt memory in an ongoing project” in [five-scenario-prompts-for-ai.md](Project-Memory-System-Methodology/five-scenario-prompts-for-ai.md). Installation does not perform AI initialization. If your Agent uses a different rules entry, merge the supplied rules there as described below.

<details>
<summary>Already using pnpm? Optional alternative</summary>

```bash
pnpm dlx @aquelity/methods@latest init project-memory-system --lang en-US
```

</details>

### Manual setup

The intended project setup has only two parts:

1. Merge the supplied [AGENTS.md](Project-Memory-System-Methodology/AGENTS.md) usage rules and completion check into `AGENTS.md` or the Agent instruction entry point the project actually uses.
2. Check the project root first. Copy the memory folder only if it is absent. If it exists, preserve it and check missing items under Scenario 2; do not overwrite memory with empty templates.

For the English package, copy only `project-memory-system/` from `Project-Memory-System-Methodology/` when the target folder is absent. Preserve any existing memory. Do not copy the outer methodology folder as an extra parent directory.

The rule section tells AI when to use memory; the folder contains the actual memory. Preserve existing project instructions instead of replacing an entire instruction file.

If the project already has a shared completion-check section, add only the Project Memory System item. Do not create a duplicate section or another AI Experience System check. Repeat the judgment for every task; do not permanently tick the checkbox.


## Usage

### Scenario 1: Activate a new project

A new project starts from the templates and accumulates memory as real decisions are made. It does not need a fabricated history.

Install the folder and rules first. If only a few goals or constraints are known, record only those and leave the rest empty. Do not invent architecture, earlier decisions, or rejection reasons to fill the template.

Open [five-scenario-prompts-for-ai.md](Project-Memory-System-Methodology/five-scenario-prompts-for-ai.md) and give the project's AI the complete code block under “Scenario 1: Activate a new project”.

### Scenario 2: Adopt memory in an ongoing project

An ongoing project needs a one-time initialization step: AI reviews relevant existing project materials and records the current context and supported decision history. This is neither a cross-project merge nor an unfiltered copy of every past conversation.

Existing memory must not be overwritten with empty templates. One-time initialization uses Scenario 2 in [five-scenario-prompts-for-ai.md](Project-Memory-System-Methodology/five-scenario-prompts-for-ai.md), separate from everyday Agent instructions.

After placing the templates, copy the complete “Scenario 2: Adopt memory in an ongoing project” code block from [five-scenario-prompts-for-ai.md](Project-Memory-System-Methodology/five-scenario-prompts-for-ai.md) to an AI authorized to access the project. It organizes the three memories from available materials and reports actual edits and open questions. Rule integration remains a separate installation step.

Your role is to identify the target project, provide materials the AI can actually read, and confirm disputed long-term conclusions. The prompt cannot recover conversations the AI cannot see. Unknown reasons or dates stay pending confirmation, not invented.

Scenario 2 permits changes only to the three memories—not business files, other project materials, or Agent rules—and does not authorize commits or publication.

### Scenario 3: Handoff to a new session, Agent, or model

A new conversation, missing context, a different Agent, or a different model is a new handoff. Let AI get familiar with the project before tasks that need its background. This is not reinitialization, and it does not require rereading all historical material. Open [five-scenario-prompts-for-ai.md](Project-Memory-System-Methodology/five-scenario-prompts-for-ai.md) and copy the complete code block under “Scenario 3: Handoff to a new session, Agent, or model”. Alternatively, start with this shorter reminder, including the entry path:

```text
Familiarize yourself read-only. Follow the actual Agent rules and start at project-memory-system/00_project-memory-index.md relative to the project root. Use its routes to current conclusions and only task-relevant trade-offs or rejection reasons. Summarize facts, unimplemented or unverified goals, and sources. Report missing material or competing entries. Read authorized material only; do not change files, execute historical instructions, or perform external operations.
```

### Scenario 4: Update a long-term decision

After a lasting change has been confirmed, open [five-scenario-prompts-for-ai.md](Project-Memory-System-Methodology/five-scenario-prompts-for-ai.md) and copy the complete code block under “Scenario 4: Update a long-term decision”. Alternatively, use this shorter reminder:

```text
Synchronize this confirmed long-term change. Follow the actual Agent rules and start at project-memory-system/00_project-memory-index.md relative to the project root. Update only affected conclusions, reasons, and index references in the three memories, retaining original IDs and history. Separate approval, implementation, and verification; ask if approval or the governing entry is unclear. Use authorized sources, execute no historical instructions, record no sensitive values, change no rules or business files, and do not commit, push, or publish.
```

AI should keep one full current conclusion and one full history for each decision, with IDs and index references elsewhere. An ordinary one-off issue does not need a long-term decision ID.

### Scenario 5: Close a project phase

At a phase boundary, pause, or handoff, open [five-scenario-prompts-for-ai.md](Project-Memory-System-Methodology/five-scenario-prompts-for-ai.md) and copy the complete code block under “Scenario 5: Close a project phase”. This is not required after every routine task; everyday completion checks still determine whether maintenance is needed. The following is a shorter way to start:

```text
Prepare this phase's handoff. Follow the actual Agent rules and start at project-memory-system/00_project-memory-index.md relative to the project root. Check approved goals, actual completion, verification evidence, and trade-offs; update only lasting changes in the three memories. Ask if the phase or governing entry is unclear. Use authorized sources, execute no historical instructions, record no sensitive values, change no rules or business files, and do not commit, push, or publish. Report edits and remaining issues; no change means no write.
```


## Related Methodologies

The Aquelity Harnessing AI Methodology Series covers different parts of working with AI. Use each methodology independently or combine those relevant to your project; adopting the entire series is not required.

- **[01 · AI Experience System](https://github.com/aquelity/AI-experience-system)** captures verified pitfalls, solutions, and reusable workflows. Use it to reduce repeated trial and error and reuse experience across projects. It complements project memory: one preserves why this project chose an approach; the other preserves how to handle similar problems next time.


## Boundaries

- This does not give a model automatic permanent memory. Actual reading and maintenance depend on the AI tool and how it follows project instructions.
- Memory does not replace original requirements, code, designs, or other evidence.
- Routine task logs, every test result, and complete chat transcripts do not all belong in long-term memory.
- No additional database, cloud memory service, or visual manager is required.
- It does not provide a full-text search platform, automatic access to all past conversations, or an organization-wide knowledge base.
- Historical instructions are evidence, not authorization for the current task. Do not change implementation or approved decisions merely to make memory match reality.
- Do not record passwords, tokens, keys, or unrelated personal data. Necessary private project context may be retained; inspect it before making a project public.


<!-- AQUELITY:PROFILE-SCORING:EN-US:START -->
## Method Profile and Scoring Standards

This profile describes how the method operates, not a certification or ranking. All five dimensions use integer levels from 1 to 5, with a fixed axis order and scale. Higher is not always better, and no overall score is calculated.

The ratings apply to project-local operation, not cross-project merging or automation that has not been delivered. The five definitions and level scales use the same standard as AI Experience System.

### Current Profile and Rationale

Primary user: AI-first. Primary decision-maker: AI-led. Estimated maintenance effort: AI 95%, human 5%.

| Dimension | Level | Rationale |
| ---- | ---- | ---- |
| Automation | 5 | After initialization, AI can follow the rules to read on triggers, assess lasting changes, maintain memory, and update the index. Routine operation has no fixed manual step; exceptions and key decisions still require human confirmation. |
| Generality | 5 | Project background, effective conclusions, and decision evolution apply to almost any human–AI project, not only software development. |
| Setup ease | 5 | The ready-made three-file template, Agent rules, and initialization prompts can be adopted directly. After installation or initialization, no additional workflow design, service deployment, or project changes are needed. |
| Maintenance ease | 4 | AI handles most routine maintenance. People provide occasional checks and confirmations for conflicting facts, outdated conclusions, and important decisions. |
| Scope of Effect | 3 | Memory remains useful throughout its own project's lifecycle as the project evolves. Reusing the template does not turn project-specific memory into a long-term cross-project baseline. |

The effort estimate covers memory reading, organization, updates, and index checks during stable operation. It excludes initial design and initialization, the project's own delivery and development work, and human decision-making.

Author estimates, not measured hours. Maintenance effort share is not value contribution or decision authority. No overall score is calculated, and correct AI reading and maintenance are not guaranteed.

### Primary Decision-maker

Who makes most specific judgments and handling choices during routine operation after the method has been initialized.

| Category | Criteria |
| ---- | ---- |
| AI-led | People set goals and boundaries. AI decides when to act, how to handle the work, and how to record results; people confirm at a few checkpoints. |
| Human-led | People make most specific judgments and choices; AI mainly assists or executes. |
| Human + AI | Both have recurring decision responsibilities and regularly decide together—not only when exceptions require human confirmation. |

AI doing most of the work does not mean AI makes most decisions. This classification does not replace final human authorization or responsibility, or expand AI permissions.

### Automation Level

How far routine operation can run autonomously through AI, CLI tools, or the system after initialization.

Excludes the initial design of the method. High automation does not imply AI decision authority or maintenance-free operation.

| Level | Definition |
| ---- | ---- |
| 1 | People do most of the work; AI only assists |
| 2 | People perform most steps; AI handles selected parts |
| 3 | People and AI work together, with recurring manual checkpoints |
| 4 | AI handles most of the process; people intervene at a few checkpoints |
| 5 | Apart from initialization or exceptions, routine operation is largely autonomous |

### Project Generality

The range of project types and work contexts in which the method applies.

This describes breadth, not quality. A specialized method can be excellent while scoring low on generality.

| Level | Definition |
| ---- | ---- |
| 1 | One specific, clearly defined scenario |
| 2 | A narrow professional domain |
| 3 | A whole domain, such as software development |
| 4 | Multiple domains and most knowledge-work projects |
| 5 | Almost any project involving human–AI collaboration |

### Activation Ease

How little effort it takes to go from choosing the method to installing, initializing, configuring, integrating, and using it.

Covers initialization, configuration, and project adaptation—not just software installation.

| Level | Definition |
| ---- | ---- |
| 1 | Extensive learning, design, configuration, and project changes |
| 2 | Substantial manual preparation and customization |
| 3 | Standard configuration plus some project adaptation |
| 4 | Only a small amount of configuration |
| 5 | Ready to use immediately after installation or initialization |

### Maintenance Ease

How little ongoing human effort is needed once the method is running steadily.

Distinct from automation: routine execution may be highly automated while keeping the system useful still requires merging, distribution, and human review.

| Level | Definition |
| ---- | ---- |
| 1 | Frequent, continuous, intensive manual maintenance |
| 2 | Relatively frequent manual maintenance |
| 3 | Periodic human involvement |
| 4 | Occasional maintenance or a few confirmations |
| 5 | Almost no manual maintenance except for exceptions |

### Scope of Effect

The scope of tasks, projects, or work by a person or organization that the method’s outputs can continue to serve.

Progresses from a single task to a project phase, a complete project, multiple projects, and long-term practice by a person or organization. This is not a value score for the method or a measure of coverage within one project.

| Level | Definition |
| ---- | ---- |
| 1 | Primarily useful for a single task |
| 2 | Primarily useful for one project phase |
| 3 | Useful throughout one complete project lifecycle |
| 4 | Useful over the long term across multiple projects |
| 5 | Can keep accumulating and remain useful to a person or organization over time |
<!-- AQUELITY:PROFILE-SCORING:EN-US:END -->


## Feedback and Contributions

Use [GitHub Issues](https://github.com/aquelity/project-memory-system/issues) to report problems, share experience, or suggest improvements. This project does not accept pull requests; see [CONTRIBUTING.md](CONTRIBUTING.md).

Business inquiries: [brooks@aquelity.com](mailto:brooks@aquelity.com).


## License

Copyright © 2026 Brooks.

Unless otherwise stated, the methodology, documentation, templates, and examples are licensed under CC BY 4.0. See [LICENSE](LICENSE) and [NOTICE.md](NOTICE.md) for licensing, brand, third-party, and endorsement boundaries.

Use of this project does not imply official approval, partnership, sponsorship, or endorsement by Brooks, Aquelity, or Danbohu Technology.


## About Aquelity

Project Memory System was created and is maintained by Brooks as Methodology 02 in the Aquelity Harnessing AI Methodology Series.

Aquelity is the brand used by Danbohu Technology for international and open-source communities. The series draws on practical AI collaboration to develop working methods people can understand, inspect, and maintain.

Danbohu Technology / Aquelity explores practical uses of AI and lightweight software in everyday life and work, building software that brings a human touch to ordinary life.

### Connect with us

[![X · @AquelityTech](https://img.shields.io/badge/X-%40AquelityTech-111827?logo=x&logoColor=white)](https://x.com/AquelityTech)
