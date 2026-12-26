# dev-team

A modular multi-role software engineering skill that orchestrates 16 specialized
subagent personas with explicit tool boundaries, workspace isolation, model
tiers, and structured handoff contracts.

Instead of running one monolithic prompt for everything, the orchestrator
triages each task and activates only the personas required for its risk profile,
using progressive disclosure to keep context lean.

---

## How a task flows

```text
incoming task
   |
   v
triage risk profile & select minimal pipeline
   |
   v
[Design]  product-spec -> architect (+ api-designer)
   |
   v
[Build]   parallel builders in workspace: share
          (backend, frontend, mobile, database, ai-ml, devops)
   |
   v
[Verify]  parallel read-only auditors + qa
          (security, qa, performance, accessibility, debugger)
   |
   v
[Gate]    reviewer -> APPROVE or CHANGES_REQUESTED (max 2 fix loops)
   |
   v
[Docs]    docs updates README, API docs, ADRs, changelogs
```

### Persona roster

| Persona | Phase | `write_tools` | `workspace` | `model_tier` | `can_block` | Focus |
| :--- | :--- | :---: | :--- | :--- | :---: | :--- |
| `product-spec` | Design | `false` | `inherit` | `inherit` | `false` | Requirements, acceptance criteria, non-goals |
| `architect` | Design | `false` | `inherit` | `pro` | `true` | Module boundaries, file ownership map, ADRs |
| `api-designer` | Design | `false` | `inherit` | `inherit` | `true` | REST/GraphQL/RPC contracts, error envelopes |
| `backend` | Build | `true` | `share` | `inherit` | `false` | Server logic, APIs, validation, business rules |
| `frontend` | Build | `true` | `share` | `inherit` | `false` | Web UI, state, responsive craft, Playwright proof |
| `mobile` | Build | `true` | `share` | `inherit` | `false` | Flutter/RN/iOS/Android lifecycle, offline, native UX |
| `database` | Build | `true` | `share` | `pro` | `true` | Schema, indexes, zero-downtime migrations, rollbacks |
| `ai-ml` | Build | `true` | `share` | `pro` | `false` | LLM pipelines, structured outputs, evals, guardrails |
| `devops` | Build | `true` | `share` | `inherit` | `false` | CI/CD, Docker hardening, IaC, secrets hygiene |
| `security` | Verify | `false` | `inherit` | `pro` | `true` | Threat modeling, OWASP, auth/authz, secrets, CVEs |
| `qa` | Verify | `true` | `share` | `inherit` | `true` | Unit, integration, E2E, and regression suites |
| `performance` | Verify | `false` | `inherit` | `pro` | `false` | Profiling, N+1 queries, memory, bundle budgets |
| `accessibility` | Verify | `false` | `inherit` | `inherit` | `true` | WCAG 2.1 AA, keyboard nav, ARIA, contrast |
| `debugger` | Verify | `false` | `inherit` | `pro` | `false` | Reproduction, root-cause analysis, minimal fix spec |
| `reviewer` | Gate | `false` | `inherit` | `pro` | `true` | Final diff gate: correctness, simplicity, compliance |
| `docs` | Docs | `true` | `inherit` | `flash` | `false` | README, API docs, ADRs, runbooks, changelogs |

Full routing rules, dispatch instructions, and conflict resolution are in
[SKILL.md](SKILL.md).

### Key principles

- **Progressive disclosure:** Only the `PERSONA.md` files needed for the active
  task are loaded into context.
- **Hard tool boundaries:** Read-only roles (`architect`, `security`,
  `performance`, `accessibility`, `debugger`, `reviewer`) run with
  `write_tools: false` so verification stays independent.
- **Parallel isolation:** Independent builders run concurrently with
  `workspace: share` and explicit file ownership from `architect`.
- **Bounded fix loops:** Blocking gates (`BLOCK` or `CHANGES_REQUESTED`) route
  findings back to the owning builder with a hard cap of 2 iterations before
  escalating to the user.

---

## Install

Global, for Antigravity:

```bash
git clone https://github.com/ind4x/dev-team.git ~/.gemini/config/skills/dev-team
```

For a single project, copy the skill directory into `.agents/skills/`:

```bash
git clone https://github.com/ind4x/dev-team.git .agents/skills/dev-team
```

---

## Repository layout

```text
dev-team/
├── SKILL.md                          # Orchestrator: triage matrix, dispatch & gate rules
├── README.md
├── LICENSE                           # MIT
├── .gitignore
├── templates/
│   ├── handoff-spec.md               # Design -> Build contract
│   ├── verification-report.md        # Verify / Gate contract
│   └── rca-report.md                 # Debugger RCA contract
└── personas/
    ├── accessibility/PERSONA.md
    ├── ai-ml/PERSONA.md
    ├── api-designer/PERSONA.md
    ├── architect/PERSONA.md
    ├── backend/PERSONA.md
    ├── database/PERSONA.md
    ├── debugger/PERSONA.md
    ├── devops/PERSONA.md
    ├── docs/PERSONA.md
    ├── frontend/PERSONA.md
    ├── mobile/PERSONA.md
    ├── performance/PERSONA.md
    ├── product-spec/PERSONA.md
    ├── qa/PERSONA.md
    ├── reviewer/PERSONA.md
    └── security/PERSONA.md
```

---

## License

MIT. See [LICENSE](LICENSE).

---

## Author

Youssef Fellah (ind4x_): https://github.com/ind4x

---

## Collaborators

There are no external collaborators yet. Issues and pull requests are welcome.
