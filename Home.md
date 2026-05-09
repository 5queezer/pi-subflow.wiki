# pi-subflow detailed guide

`pi-subflow` is a Pi extension and TypeScript orchestration core for delegating bounded work to isolated subagents. It supports single-task, chain, parallel, and DAG workflows.

Use it when one assistant turn should coordinate multiple focused agents: independent code reviewers, staged scout → implementer → reviewer handoffs, or fan-out/fan-in research with a final verifier. Do not use it for small direct tasks the current assistant can do faster by itself.

## Workflow modes

| Mode | Use when | Input shape |
| --- | --- | --- |
| Single | exactly one focused subagent task is useful | `agent` + `task` |
| Chain | a linear pipeline where each step may consume the immediately previous result | `chain: [{ agent, task }]` with optional `{previous}` |
| Parallel | 2+ independent tasks can run concurrently | `tasks: [...]` with no `dependsOn` |
| DAG | named dependencies, parallel stages, and verifier fan-in | `tasks: [...]` with `dependsOn`, or `dagYaml` shorthand |

### Chain vs DAG

A DAG can model chain ordering by making each task depend on the previous task, but the modes are intentionally different:

- `chain` is an ergonomic linear pipeline. Each step runs after the previous step and can splice the previous step's output into its prompt with `{previous}`.
- `dag` is a named dependency graph. Dependencies control scheduling and failure propagation. Dependency outputs are automatically injected only for `role: "verifier"` tasks.

Use `chain` for simple scout → implementer → reviewer handoffs. Use `dag` for named tasks, fan-out/fan-in, parallel dependency stages, verifier synthesis, or graph validation.

## DAGs

DAG mode runs dependency stages in order. Tasks with no dependencies run first; dependent tasks run only after prerequisites complete. Verifier tasks receive dependency outputs automatically.

Example task array:

```json
{
  "tasks": [
    {
      "name": "api-review",
      "agent": "reviewer",
      "task": "Review src/index.ts and public exports",
      "tools": ["read"],
      "model": "openai-codex/gpt-5.4-mini"
    },
    {
      "name": "tests-review",
      "agent": "reviewer",
      "task": "Review tests for missing failure-path coverage",
      "tools": ["read"],
      "model": "openai-codex/gpt-5.4-mini"
    },
    {
      "name": "final-verdict",
      "agent": "reviewer",
      "role": "verifier",
      "dependsOn": ["api-review", "tests-review"],
      "task": "Synthesize dependency outputs into a prioritized verdict",
      "tools": ["read"],
      "model": "openai-codex/gpt-5.4-mini"
    }
  ]
}
```

### `dagYaml` shorthand

For LLM-authored DAGs, the Pi tool accepts `dagYaml`. The YAML root is a mapping from task names to task fields. `needs` is normalized to `dependsOn`; use one or the other, not both.

```yaml
api-review:
  agent: reviewer
  task: Review src/index.ts and public exports
  tools: [read]
  model: openai-codex/gpt-5.4-mini

tests-review:
  agent: reviewer
  task: Review tests for missing failure-path coverage
  tools: [read]
  model: openai-codex/gpt-5.4-mini

final-verdict:
  agent: reviewer
  role: verifier
  needs: [api-review, tests-review]
  task: Synthesize dependency outputs into a prioritized verdict
```

The shorthand is only an authoring format at the Pi tool boundary. Internally it becomes the same `tasks` array. It supports an intentionally small subset: task mappings, scalar strings, inline string arrays such as `[read, bash]`, one nested `jsonSchema.required` mapping, and `|`/`>` block strings. YAML anchors, aliases, and advanced tags are not supported.

### Supported task fields

| Field | Type / values | Notes |
| --- | --- | --- |
| `name` | string | Required for DAG task arrays; implicit from each `dagYaml` top-level key. |
| `agent` | string | Required agent name. |
| `task` | string | Required prompt text for the subagent. |
| `cwd` | string | Optional working directory; workflow slash commands reject absolute paths and `..`. |
| `dependsOn` / `needs` | string[] | DAG dependencies; `needs` is a `dagYaml` alias and cannot be combined with `dependsOn`. |
| `role` | `worker` \| `verifier` | Omit for normal workers; verifier tasks receive dependency outputs. |
| `authority` | `read_only` \| `internal_mutation` \| `external_side_effect` | Drives retry and policy behavior. |
| `tools` | string[] | Minimum tool subset for the subagent. |
| `model` | string | Model identifier passed through the Pi model registry by the SDK runner. |
| `thinking` | `off` \| `minimal` \| `low` \| `medium` \| `high` \| `xhigh` | Can be set globally, per task, or in agent frontmatter. |
| `expectedSections` | string[] | Markdown headings that must appear in successful task output. |
| `jsonSchema.required` | string[] | Minimal JSON-output validation: task output must parse as JSON and named required fields must be present. |

### DAG validation

Validation happens before execution. Invalid graphs fail before any subagent runs.

| Invalid DAG | Error |
| --- | --- |
| duplicate task name | `duplicate DAG task name: dup` |
| missing dependency | `task verify depends on missing task missing` |
| self-dependency | `task loop cannot depend on itself` |
| dependency cycle | `dependency cycle: a -> b -> a` |

Verifier fan-in shortcut: if a task has `role: "verifier"` and no explicit `dependsOn`, it depends on all non-verifier tasks.

## Installation

### Published package

After the package is published, install it as a Pi package:

```bash
pi install npm:pi-subflow
```

For one-off testing without adding it to settings:

```bash
pi -e npm:pi-subflow
```

### Local development install

```bash
git clone <repo-url> pi-subflow
cd pi-subflow
npm install
npm run build
pi -e ./dist/extension.js
```

During local development, you can symlink the built extension into Pi's global extension directory:

```bash
ln -sfn "$PWD/dist" ~/.pi/agent/extensions/subflow
```

Run `/reload` in Pi after rebuilding.

## Usage in Pi

Once loaded, Pi gets a `subflow` tool. Example request:

```text
Use subflow to run three read-only code review agents in parallel:
1. API surface review
2. test coverage review
3. README/docs review
Then run a verifier that synthesizes the findings.
Use cheap models for the first three tasks and a stronger model for the verifier.
```

For explicit DAGs, `dagYaml` is the most compact authoring form:

```yaml
api-review:
  agent: reviewer
  task: Review src/index.ts and public exports

test-review:
  agent: reviewer
  task: Review tests for coverage gaps

final-verdict:
  agent: reviewer
  role: verifier
  needs: [api-review, test-review]
  task: Synthesize findings into a prioritized verdict
```

The extension records JSONL history to `.pi/subflow/runs.jsonl` in the active project. An interactive history browser is planned, but is not registered until its TUI behavior is stable.

## Workflow templates and slash commands

Copy/paste templates from [`examples/workflows/`](https://github.com/5queezer/pi-subflow/tree/main/examples/workflows), then adjust agent names, target paths, and task text.

A JSON Schema for editor documentation and YAML language-server validation is available at [`schemas/subflow-dag.schema.json`](https://github.com/5queezer/pi-subflow/blob/main/schemas/subflow-dag.schema.json). Templates include this header so compatible editors can validate the YAML shape and offer completions:

```yaml
# yaml-language-server: $schema=../../schemas/subflow-dag.schema.json
```

The schema validates task fields, required `agent`/`task` strings, allowed enum values, and the `needs`/`dependsOn` mutual exclusion. Runtime DAG validation still handles graph semantics such as missing dependencies, self-dependencies, duplicate names, and cycles.

To make a template available as an immediate slash command, copy it into `.pi/subflow/workflows/` or `~/.pi/agent/subflow/workflows/`. At Pi session start the extension registers every `.yaml` or `.yml` file with a safe filename as a command named after the file stem:

```text
.pi/subflow/workflows/code-review.yaml -> /code-review
.pi/subflow/workflows/docs-consistency.yaml -> /docs-consistency
```

Running one of these commands executes the DAG immediately, without asking the LLM to call the `subflow` tool.

Prompt stubs are generated under `.pi/subflow/prompts/` for project workflow files and `~/.pi/agent/subflow/prompts/` for user workflow files when no manually authored prompt file with the same name exists. Those directories are returned from `resources_discover.promptPaths`.

Stable workflow-command behavior:

- repo-local `.pi/subflow/workflows/*.yaml` / `.yml` and user `~/.pi/agent/subflow/workflows/*.yaml` / `.yml` files with safe basenames are registered during session startup
- project workflows win when a user workflow has the same command name
- prompt-template names can collide with normal Pi prompts such as `~/.pi/agent/prompts/*.md`; Pi reports prompt collisions and keeps the first loaded prompt template
- registered workflow extension commands are handled before prompt-template expansion
- only generated stubs carrying the pi-subflow marker are overwritten or removed during refresh; manually authored prompt files are left intact
- recent chat history is prepended to every workflow task as `Recent conversation context`
- text after the slash command is prepended as `Workflow command arguments`; empty command arguments become `(none provided)`
- commands such as `/bug-investigation failing npm test output...` pass the user's request to every subagent
- completion adds a notification, a concise chat-history result, and an entry in `.pi/subflow/runs.jsonl`
- workflow commands resolve both user and project-local agents and still ask for project-agent and external-side-effect confirmations
- workflow task `cwd` values must be relative and cannot contain `..`
- run `/reload` after adding, removing, or renaming workflow files

Templates:

| Template | Use when | Path |
| --- | --- | --- |
| Code review fan-in | independent API, tests, and docs reviewers should feed one verdict | `examples/workflows/code-review.yaml` |
| Implementation planning | requirements, architecture, and risk scouts should feed one implementation plan | `examples/workflows/implementation-planning.yaml` |
| Research synthesis | web, repository, and docs research should be reconciled into one answer | `examples/workflows/research-synthesis.yaml` |
| Docs consistency | README, ADR, and LLM-facing guidance should be checked together | `examples/workflows/docs-consistency.yaml` |
| Bug investigation | repro, code-path, and test-gap scouts should feed one root-cause analysis | `examples/workflows/bug-investigation.yaml` |

These examples intentionally use generic agent names such as `reviewer`, `planner`, `researcher`, and `debugger`. Rename them to match agents installed in your Pi user or project agent directories.

## TypeScript API

```ts
import { MockSubagentRunner, runDag } from "pi-subflow";

const runner = new MockSubagentRunner({
  scout: async ({ task }) => `found: ${task}`,
  reviewer: async ({ task }) => `verified:\n${task}`,
});

const result = await runDag(
  {
    tasks: [
      { name: "frontend", agent: "scout", task: "Inspect frontend auth" },
      { name: "backend", agent: "scout", task: "Inspect backend auth" },
      {
        name: "verify",
        agent: "reviewer",
        role: "verifier",
        dependsOn: ["frontend", "backend"],
        task: "Synthesize findings",
      },
    ],
  },
  { runner },
);

console.log(result.status, result.output);
```

Primary exports:

- `runSingle`, `runChain`, `runParallel`, `runDag`
- `validateDagTasks`, `planDagStages`
- `discoverAgents`
- `validateExecutionPolicy`
- `appendRunHistory`
- `MockSubagentRunner`, `PiSdkRunner`
- `registerPiSubflowExtension`, `piSubflowExtension`

## Configuration and policy

### Agent scope

Agents are markdown files discovered from user and/or project directories. Project-local agents require confirmation in interactive sessions unless explicitly disabled.

```json
{
  "agentScope": "both",
  "confirmProjectAgents": true
}
```

### Tools

Set the minimum tool subset each subagent needs:

```json
{
  "tools": ["read", "grep", "find"]
}
```

By default, explicit task tools are checked against this runtime allowlist:

```text
read, bash, grep, find, ls, edit, write
```

Embedders can override the allowlist through `registerPiSubflowExtension(..., { allowedTools })`.

### Models and thinking

Set `model` and `thinking` globally, per task, or in agent frontmatter. Explicit task values win over agent defaults. Supported `thinking` values are `off`, `minimal`, `low`, `medium`, `high`, and `xhigh`.

```json
{
  "model": "openai-codex/gpt-5.4-mini",
  "thinking": "low"
}
```

### Risk and retries

External side-effect tasks require high risk tolerance and confirmation or explicit bypass. Mutating and external-side-effect tasks are not retried, even when `maxRetries` is greater than 1.

```json
{
  "riskTolerance": "high",
  "maxRetries": 2,
  "timeoutSeconds": 120,
  "maxTurns": 40
}
```

## Architecture

Important boundaries:

- Workflow functions are independent from Pi UI concerns.
- `SubagentRunner` isolates orchestration from real Pi execution.
- `PiSdkRunner` creates a fresh in-memory Pi SDK session per subagent run.
- Agent markdown is included as quoted untrusted context, below system and caller instructions.
- DAG normalization, validation, and planning live behind the DAG validation boundary.

High-level flow:

```text
Pi extension subflow tool
  -> policy and tool allowlist
  -> flow selector: single, chain, parallel, DAG
  -> DAG validation and stage planning when needed
  -> SubagentRunner
  -> PiSdkRunner or MockSubagentRunner
  -> JSONL history and renderer
```

## Development

```bash
npm install
npm run build
npm test
```

Before claiming a change is complete, run:

```bash
npm run build && npm test
```

Husky installs from the `prepare` script and runs the same build-plus-test check in `.husky/pre-commit` before commits.

The test suite covers orchestration behavior, DAG validation, policy checks, Pi extension rendering, JSONL run history recording, SDK runner behavior, and LLM-facing prompt guidance.

## Troubleshooting

### Pi still shows old DAG validation errors

If invalid DAGs return a generic error such as:

```text
dependency cycle or unknown dependency among: ...
```

Pi may be loading an older extension implementation. Check for conflicts:

```bash
ls -la ~/.pi/agent/extensions
readlink -f ~/.pi/agent/extensions/subflow
```

The local development symlink should point to:

```text
/home/christian/Projects/pi-subflow/dist
```

Rebuild and reload:

```bash
npm run build
# then run /reload inside Pi
```

### Invalid role errors

Only these task roles are valid:

```text
worker, verifier
```

Omit `role` for normal worker tasks. Do not use invented roles such as `researcher`.

### Verifier did not receive dependency outputs

Dependency outputs are injected for verifier tasks. Set:

```json
{ "role": "verifier" }
```

on synthesis, judge, or validation nodes that need dependency context.

## Roadmap

The current DAG validation boundary is intentionally small and dependency-free. Before adding conditional branches, nested workflows, dynamic dependency graphs, or graph visualization, the project should re-evaluate a graph library such as `graphlib` and treat validation as a workflow IR boundary.

## Architecture decision records

ADRs live in [`docs/adr/`](https://github.com/5queezer/pi-subflow/tree/main/docs/adr):

- [`ADR 0001: Use PocketFlow for the subagent orchestration core`](https://github.com/5queezer/pi-subflow/blob/main/docs/adr/0001-pocketflow-orchestration-core.md)
- [`ADR 0002: Introduce a DAG validation boundary before advanced workflow features`](https://github.com/5queezer/pi-subflow/blob/main/docs/adr/0002-dag-validation-ir-boundary.md)

Keep the README, wiki, ADRs, and the `subflow` tool's LLM-facing `promptSnippet` / `promptGuidelines` synchronized when behavior, schema, validation, public API, install/test commands, or design rationale change.

## License

ISC
