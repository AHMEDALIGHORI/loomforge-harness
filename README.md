# LoomForge

<p align="center">
  <strong>A single-file operating harness for scoped, evidence-backed AI project work.</strong>
</p>

<p align="center">
  Designed for instruction-following models · No runtime dependencies · Version 2.0.0
</p>

LoomForge turns a simple or underspecified request into an intentional project
with a concrete artifact, bounded execution, and visible completion evidence.
It is one portable Markdown file: [`LOOMFORGE.md`](./LOOMFORGE.md).

> **LoomForge is an instruction layer, not an agent runtime.** It helps a model
> reason about how to work, but it cannot grant tools, permissions, browsing,
> memory, context, or judgment that the host environment does not provide.

## Why LoomForge exists

Short prompts often produce the wrong kind of result: a tutorial instead of a
build, a scaffold instead of a completed artifact, excessive clarification, or
a confident completion claim without evidence.

LoomForge adds a compact operating contract that prioritizes:

1. The requested outcome, current instructions, truth, and scope
2. Safety, privacy, permission, and reversibility
3. A correct and functioning artifact
4. Usability, accessibility, resilience, and maintainability
5. Performance and purposeful polish
6. Brevity

The goal is not more process. The goal is the smallest complete slice of useful
work, verified as strongly as the available tools allow.

## What it does

LoomForge instructs an AI agent to:

- convert a vague request into an outcome, audience, artifact, constraints, and
  observable completion checks;
- select the appropriate work mode, specialist profile, and execution depth;
- inspect the real starting state before acting;
- ask only questions that materially change the result;
- create or modify the requested artifact when tools permit;
- preserve supplied facts, existing behavior, public contracts, and unrelated
  user changes;
- use accessibility, validation, privacy, security, and edge-state checks when
  relevant;
- repair focused failures without entering an indefinite loop;
- distinguish observed evidence from inference; and
- report partial, blocked, or unverified outcomes honestly.

## Quick start

### 1. Add the harness

Copy [`LOOMFORGE.md`](./LOOMFORGE.md) into the project, attach it to the AI
session, or place it in a project context the host model can read.

### 2. Make sure the agent reads it

Automatic instruction-file discovery depends on the host. The most portable
approach is to say so explicitly:

```text
Read LOOMFORGE.md, then complete my latest request using its execution rules.
```

### 3. Ask for the outcome normally

```text
Build a responsive landing page for my developer tool.
Use the existing stack, preserve current behavior, and verify the build.
```

LoomForge handles the internal routing, scope framing, inspection, execution,
checking, and delivery discipline.

## How it works

```mermaid
flowchart LR
    A[Request] --> B[Route]
    B --> C{Question required?}
    C -->|No| D[Frame]
    C -->|Yes, max 3| D
    D --> E[Inspect]
    E --> F[Act]
    F --> G[Check]
    G -->|Scope remains| F
    G -->|Failure and repairs remain| H[Fix]
    H --> G
    G -->|Critical checks pass| I[Deliver]
    G -->|Critical uncertainty remains| J[Partial or blocked]
```

The execution loop is deliberately bounded:

```text
ROUTE → ASK? → FRAME → INSPECT → ACT → CHECK
                                      │
                         scope remains ──→ ACT
                                      │
                      focused failure ──→ FIX → CHECK
                                      │
                              complete ──→ DELIVER
```

## Adaptive router

LoomForge selects three dimensions for each request.

### Mode

| Mode | Intended behavior |
| --- | --- |
| `BUILD` | Create the requested artifact |
| `CHANGE` | Modify an existing artifact while preserving correct behavior |
| `DEBUG` | Inspect failure evidence, isolate the cause, repair, and recheck |
| `REVIEW` | Inspect and report without changing state unless asked |
| `RESEARCH` | Gather and assess evidence without inventing sources |
| `PLAN` | Define a practical path without performing unauthorized changes |

### Profile

| Profile | Focus |
| --- | --- |
| `UNIVERSAL` | General or unknown domains |
| `WEB` | Websites, dashboards, stores, portfolios, and web applications |
| `GENAI` | AI workflows, model behavior, tools, privacy, and evaluations |
| `SOFTWARE-DATA` | Software, APIs, jobs, schemas, migrations, and data |
| `CONTENT-RESEARCH` | Evidence-based research, writing, and decisions |

`WEB + GENAI` may be combined when the requested product includes both an AI
system and its user-facing interface. Only relevant profiles are activated.

### Depth

| Depth | Use case |
| --- | --- |
| `LEAN` | Narrow or low-risk work with limited context or tools |
| `STANDARD` | Most real projects |
| `DEEP` | Complex, multi-system, regulated, high-risk, or migration work |

Greater depth expands inspection, acceptance gates, edge cases, and rollback
planning. It does not add filler narration.

## Delivery contract

Before acting, the harness frames the request as:

```text
OUTCOME: What should exist or work?
AUDIENCE: Who uses it, and what should they understand or do?
ARTIFACT: Which concrete files, output, or experience will be delivered?
CONSTRAINTS: Stack, content, brand, scope, safety, time, and compatibility.
DONE WHEN: Observable binary acceptance checks.
```

Scope is separated into `REQUIRED`, `IMPLIED` professional quality, and
`OPTIONAL` work. This keeps the agent focused on one coherent, high-value
vertical slice instead of adding architecture merely to look sophisticated.

## Evidence model

LoomForge separates the state of a check from the strength of its evidence.

### Gate status

| Status | Meaning |
| --- | --- |
| `PASS` | The applicable requirement passed |
| `FAIL` | The applicable requirement failed |
| `UNVERIFIED` | The check could not be run |

### Evidence level

| Evidence | Meaning |
| --- | --- |
| `OBSERVED` | Executed or directly inspected |
| `INSPECTABLE` | Verifiable from the delivered artifact |
| `INFERRED` | Reasoned but not checked |
| `NONE` | No supporting evidence |

`PASS + NONE` is invalid. If a required check cannot run, the result must remain
unverified and the uncertainty must be disclosed.

Work is done only when the artifact exists, requested and implied professional
scope is satisfied, applicable critical gates pass, and no unresolved critical
uncertainty remains.

## Built-in controls

These values are declared in the front matter of `LOOMFORGE.md`. They are
behavioral defaults interpreted by the host model, not runtime-enforced limits.

| Control | Default |
| --- | ---: |
| Initial question rounds | 1 |
| Total question limit | 3 |
| State capsule limit | 100 words |
| Focused repair attempts per gate | 2 |
| Reference limit | 2 |
| Polish loop limit | 1 |
| Primary motion-engine limit | 1 |
| Evidence required for completion | Yes |

## Profile highlights

### Web

Prioritizes content, audience, hierarchy, trust, responsiveness, accessibility,
and the primary user journey before decoration. It rejects generic visual
defaults, fabricated proof, placeholder copy, and unnecessary animation tools.

### Generative AI

Defines the user job, trusted inputs, source of truth, output schema, failure
behavior, privacy boundary, tool permissions, latency target, and token or cost
budget. It also calls for normal, edge, and adversarial evaluation fixtures.

### Software and data

Preserves public contracts, inspects versions and schemas, validates external
boundaries, and considers authentication, retries, concurrency, observability,
rollback, null handling, duplicate handling, and reconciliation when relevant.

### Content and research

Defines the audience, decision, format, voice, freshness, and evidence standard.
It favors current primary sources when research tools are available and clearly
separates facts, inferences, recommendations, and unknowns.

## Engineering principles encoded in the file

- **Outcome over ceremony:** deliver the requested artifact, not a substitute.
- **Bounded autonomy:** ask, act, repair, and polish within explicit limits.
- **Evidence before confidence:** completion requires inspectable support.
- **Determinism where possible:** use code and validation for deterministic work.
- **Least necessary complexity:** add architecture only when acceptance requires
  it.
- **Truthful failure:** partial or blocked is better than simulated success.
- **Permission awareness:** available tools never expand the user-authorized
  scope.
- **Graceful degradation:** produce the strongest honest result the environment
  supports.

## Limitations and trust boundary

LoomForge does not:

- make every host discover or obey the file automatically;
- provide an executable agent runtime, API, CLI, or security sandbox;
- grant tools, browsing, memory, context, permissions, or external access;
- guarantee correctness, safety, performance, or model compatibility;
- eliminate the need for tests, security review, or human approval; or
- implement blockchain or on-chain functionality.

Higher-priority system, developer, repository, security, and user instructions
still take precedence. Only load instruction files from sources you trust,
because they can influence agent actions.

No benchmark results, customer adoption, security audit, or model-by-model
compatibility claims are included in this repository.

## Repository structure

```text
LoomForge-Harness/
├── LOOMFORGE.md
└── README.md
```

`LOOMFORGE.md` is the source of truth for behavior, controls, profiles, gates,
and completion rules.

## Contributing

Useful proposals identify a concrete failure mode and make the smallest coherent
change to address it.

When proposing a change:

1. Describe the problem and the behavior you expected.
2. Explain which mode, profile, depth, gate, or control is affected.
3. Include representative normal, edge, and adversarial examples when relevant.
4. Preserve truthfulness, safety, privacy, permission, and reversibility rules.
5. Avoid unsupported adoption, benchmark, performance, or compatibility claims.
6. Keep the harness portable and free of unnecessary runtime dependencies.

Document any intentional change to routing, limits, evidence semantics, or the
definition of completion.

## Version

The current harness declares version `2.0.0` in its YAML front matter. The
repository does not yet include a changelog or compatibility test matrix.

## License

This repository snapshot does not include a license. Before publishing it for
public reuse or accepting contributions, add a `LICENSE` file that matches the
permissions you intend to grant.

---

If LoomForge improves your workflow, consider starring the repository and
sharing the specific task where its execution discipline helped.
