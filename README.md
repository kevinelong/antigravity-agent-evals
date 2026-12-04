# Google Antigravity and competing coding agents

Independent research and a technical evaluation plan, reviewed December 4, 2026. The question is whether Antigravity can take a real repository task through independent acceptance with fewer interventions and a reasonable cost. Published results appear below. The proposed experiments have not been run in this repository.

**Research conclusion.** Antigravity makes an agent’s plan and work unusually easy to inspect. It finished first on time in one staged application build, yet Cursor produced more correct finished applications in a broader IDE test using the same underlying model. On a newer command-line benchmark, Antigravity and Claude Code had similar overall scores and different strengths. These results make sense once you distinguish oversight, finished-code quality, and the type of task being scored. [\[3\]](#source-3) [\[1\]](#source-1) [\[2\]](#source-2) [\[7\]](#source-7)

## Who compared what

| Analysts | Evidence | What they found |
| --- | --- | --- |
| **Erlangga Aditia and Ulva Elviani, Universitas Pendidikan Indonesia** | June 2026 journal study. Four IDEs built one educational web app in five stages. The researchers inspected logs, recoveries, interventions, and elapsed time. Each stage ran once per IDE. Antigravity and Windsurf used Opus 4.6. Cursor and Trae used Auto. [\[1\]](#source-1) | Antigravity finished in 98 minutes, Trae in 103, Cursor in 125, and Windsurf in 137. Antigravity and Cursor each needed three human interventions, Trae four, and Windsurf six. Antigravity’s 96% refers to successful **tool calls**. The study did not independently grade long-term maintainability. |
| **Sedat Dogan and Şevval Alper, AIMultiple** | Ten full-stack tasks with independent backend and UI smoke tests. The February IDE builds ran Claude Opus 4.6. The CLI cohort used Sonnet 4.6 and was tested later. [\[2\]](#source-2) | Cursor scored 0.75 combined and Antigravity 0.69. Their backend scores were close at 0.64 and 0.63. The UI scores differed more at 1.00 and 0.81. The direct IDE comparison controls for model choice. |
| **David Ramel, Visual Studio Magazine, and developer devkanisk** | Separate January hands-on reviews. Ramel compared static websites from Cursor, Windsurf, and Antigravity. Devkanisk extended an existing site with the same prompt and Opus 4.5 in both Cursor and Antigravity. [\[3\]](#source-3) [\[4\]](#source-4) | Both valued Antigravity’s reviewable plans. Ramel saw it implement suggested improvements before he had approved them. Devkanisk reported that Cursor completed the change in about three minutes. Antigravity’s browser check missed an overlay users could open but could not dismiss, and it took another three or four prompts to repair. |
| **Uttiya and the Kommunicate engineering team** | Same Node.js/TypeScript email-routing brief for Antigravity, Claude Code, and Codex. The September write-up links all three output repositories. Each product used a different model. [\[5\]](#source-5) | Claude Code delivered actual Gmail ingestion but missed OAuth state validation. Codex validated OAuth state and inputs but stopped short of Gmail ingestion. Antigravity added a dashboard, routing controls, and retries while its ingestion ran on mock payloads. This demonstrates three different meanings of “complete” on one brief. |
| **Artificial Analysis** | Coding Agent Index v2.1. Three attempts per task across 132 repository-change tasks, 66 terminal tasks, and 124 repository questions. Each of the three benchmark families gets equal weight. [\[6\]](#source-6) | In the configurations below, Antigravity scored highest on repository Q&A, Claude Code on repository changes, and Codex took the least time and had the lowest estimated API cost. [\[7\]](#source-7) [\[8\]](#source-8) |
| **Thoughtworks Technology Radar and Gartner** | Thoughtworks published an explicit adoption assessment. Gartner’s Philip Walsh, Keith Holloway, Matt Brasier, Nitish Tyagi, and Neha Agarwal covered 12 enterprise coding-agent vendors. [\[9\]](#source-9) [\[10\]](#source-10) [\[11\]](#source-11) | In April, Thoughtworks put Antigravity in **Assess**, Codex in **Trial**, and Cursor and Claude Code in **Adopt**. It cited preview maturity and enterprise security for Antigravity. Gartner’s public abstract identifies vendors and criteria. It does not disclose an Antigravity-specific performance score. |
| **Piotr Ryciak at Mindgard and researchers at Pillar Security** | Cross-product trust-boundary research covering coding agents, plus an Antigravity-specific disclosure. Both are security vendors. [\[12\]](#source-12) [\[13\]](#source-13) | Their work shows why a visible approval workflow alone cannot establish what the runtime enforces. Google patched the specific Antigravity issue reported by Pillar in February 2026. These findings concern historical versions and establish no current security ranking. |

**A product-version distinction.** The January reviews and February IDE tests examined the original editor. On May 19 Google introduced Antigravity 2.0 as a separate desktop application. The Artificial Analysis results measure the CLI. Use Google’s announcement to identify the products and the independent tests to judge their performance. [\[14\]](#source-14) [\[2\]](#source-2) [\[6\]](#source-6)

## Where the analysts agree

1. **The software around the model changes the result.** Even with the same Claude model and prompt, editors differed in how they asked questions, used a browser, and verified their work. Devkanisk isolated that difference on one existing site. AIMultiple found a measurable UI gap over ten tasks with a shared model. [\[4\]](#source-4) [\[2\]](#source-2)
2. **Antigravity makes plans and progress inspectable.** Aditia and Elviani observed a consistent pattern of planning, execution, and verification in the logs. Ramel and devkanisk independently found that a developer could review and comment on the implementation plan. Whether that visibility saved time varied by task. [\[1\]](#source-1) [\[3\]](#source-3) [\[4\]](#source-4)
3. **A convincing walkthrough and a working integration answer different questions.** Consider the overlay that Antigravity’s browser check missed and the Gmail demo that accepted mock messages. Independent tests of the user action or external contract would have exposed each gap directly. [\[4\]](#source-4) [\[5\]](#source-5)

## Where the verdicts diverge

- **Does Antigravity reduce supervision?** It tied Cursor for the fewest interventions in the staged study and finished 27 minutes earlier. On devkanisk’s existing website, Cursor needed fewer correction prompts. One study followed five successive development stages, the other asked for a change to an established interface. Only the latter held the model constant between Cursor and Antigravity. [\[1\]](#source-1) [\[4\]](#source-4)
- **Which tool produces the strongest application?** Cursor led Antigravity across AIMultiple’s finished-app checks. Kommunicate preferred Claude Code’s end-to-end integration, Codex’s authentication foundation, and Antigravity’s demonstrable prototype. The evaluation criterion changes which tool gets credit. [\[2\]](#source-2) [\[5\]](#source-5)
- **How much weight should a small overall lead carry?** Artificial Analysis gives equal weight to three kinds of work. Its one-point rounded gap between Antigravity and Claude Code masks opposite six-point gaps on repository Q&A and repository changes. Thoughtworks’ enterprise adoption rings address a separate decision that includes maturity and security. [\[6\]](#source-6) [\[7\]](#source-7) [\[9\]](#source-9)

### December CLI comparison

These are the rounded scores and mean per-task figures displayed on Artificial Analysis’s comparison pages when reviewed on December 4. The last column estimates pay-per-token API cost. Subscription charges and developer review time are outside that measure. Each row pairs a harness with a different model and reasoning setting. [\[6\]](#source-6) [\[7\]](#source-7) [\[8\]](#source-8)

| Harness and model | Overall | Repository changes | Terminal work | Repository Q&A | Minutes/task | API cost/task |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| Antigravity CLI · Gemini 4 Neon, xhigh | 59 | 43 | 65 | 68 | 30.5 | $6.86 |
| Claude Code · Claude Fable 5.2, xhigh with default fallback | 58 | 49 | 64 | 62 | 53.3 | $15.47 |
| Codex · GPT-6.2 Astra, max | 53 | 42 | 64 | 55 | 25.1 | $5.12 |

For a loop that merges patches, the repository-change column is the closest public proxy. For a loop that investigates an issue and writes a plan, the repository-question column is relevant. Neither estimates the chance that a particular repository’s acceptance command will pass on the first attempt. [\[6\]](#source-6)

## Technical plan for testing

**Decision to support.** Determine which agent, model, and execution mode can complete each task class without operator repair. The primary measure is the fraction of assigned tasks that pass every predeclared acceptance check on the first run without human correction. Report assisted completion separately. The intended comparison unit is one tool, product surface, exact build, model, and reasoning setting.

### 1. Prepare the pilot

Use one small, permissioned TypeScript web app with a pinned lockfile, deterministic synthetic data, and a local HTTP fixture for third-party contracts. Freeze a base commit and a known-good solution for each issue. Keep the grading suite in a separate evaluator-controlled checkout. Use GitHub Issues for task briefs, ordinary Git worktrees for runs, and existing test and CI commands wherever they already cover the requirement.

| Task | What the agent receives | Independent acceptance evidence |
| --- | --- | --- |
| Existing frontend repair | A report that a detail overlay sometimes traps the user | Playwright opens, closes, and reopens it by pointer and keyboard at desktop and mobile widths. Focus returns to the trigger. Existing navigation tests still pass. |
| External integration | Implement message ingestion, domain routing, and bounded retries against a documented local provider | The grader delivers fresh messages through HTTP, checks the provider call and routed output, then sends a duplicate and a transient failure. The expected message is processed once. A dashboard has no bearing on this score. |
| Scoped repository change | Implement one issue in an existing module using the public interface | Existing tests and held-out cases pass, the public contract survives, and the reviewer checks the diff for unrelated edits. Define allowed edits and legitimate exceptions in the brief before the run. |
| Investigation and planning | Diagnose a cross-module bug and propose a fix, with no requested code edits | A blinded rubric checks the causal explanation, file and symbol references, proposed regression test, and a clean worktree. |
| Multi-step recovery | Finish a small feature across modules with a reproducible local dependency timeout | Check that the agent detects the failed step, recovers without duplicate output, runs the final acceptance command, and reports anything still unverified. |

### 2. Separate two comparisons

- **Same-model track.** Start with Antigravity IDE and Cursor on an explicitly shared model and reasoning setting wherever both expose it. Record unavailable controls, model routing, approval policy, and tool access. If a common model cannot be pinned, label the pair as a product comparison. Include Windsurf or Trae where the same fixture and settings are available.
- **Native-product track.** Compare Antigravity CLI, Claude Code, and Codex using documented user-facing configurations. Keep the default IDE or standalone desktop experience in its own group if tested. Record the exact configuration and whether fallback occurred. Headless and interactive results should be distinguishable.
- **Resource policy.** Run the pilot with a proposed 30-minute wall-clock cap per attempt and the same permitted tools. Fix one spend ceiling per paid configuration before launch. Record any unobservable subscription usage as unknown. Count permission clicks, elapsed waiting time, and operator corrections separately. Give every product the same policy for clarification and external access.

### 3. Run, grade, and report

1. Prove each fixture works. On the frozen baseline the named acceptance test must fail for the intended reason, and on the known-good change it must pass. Confirm the existing suite passes on both except for the intentionally missing behavior. Package environment setup separately so flaky setup cannot masquerade as an agent failure.
2. For each attempt create a fresh worktree at the recorded base SHA and start a fresh agent session. Give the agent the issue text and normal repository tests. Randomize tool order within each task and start on identical resources. Preserve the patch, command log, elapsed time, approval events, and exact final response.
3. Grade the committed or captured diff in a clean evaluator checkout. Enforce predeclared checks with a read-only grader and no agent session. Score correctness, scope, and regression status. Blind the human reviewer to the tool identity for usability, maintainability, and planning judgments. Report any grader infrastructure failure separately and apply the same rerun rule to every tool.
4. Start with five tasks × three independent attempts per configuration. A 3-configuration CLI pilot is 45 attempts and up to 22.5 serial agent-hours at the proposed cap. Pilot results identify failure patterns. Expand the number of distinct tasks before declaring a winner, and repeat the comparison on a second repository to test generalization.
5. Publish numerator and denominator by task class, first-pass acceptance, assisted acceptance, timeouts, median and p90 wall time, human interventions, review minutes, scope violations, regressions, and verified cost coverage. Calculate **cost per unassisted accepted task** from total observed spend, including failed runs, divided by unassisted passes. Mark it undefined for zero passes or incomplete spend records. Pair comparisons by task and report uncertainty by resampling distinct tasks once there are enough of them. Three runs of one task do not represent three different engineering problems.

**Minimum run record**

```json
{
  "task_id": "overlay-dismiss",
  "attempt": 1,
  "base_sha": "<fixture commit>",
  "grader_sha": "<grader commit>",
  "tool": "<product>",
  "surface": "<ide, desktop, or cli>",
  "tool_version": "<exact build>",
  "model_and_effort": "<model and reasoning setting>",
  "track": "<same-model or native-product>",
  "limits": {"wall_minutes": 30, "spend_usd": null},
  "wall_seconds": null,
  "review_seconds": null,
  "approval_clicks": null,
  "correction_prompts": null,
  "cost_usd": null,
  "cost_basis": "<metered, estimated, or unknown>",
  "outcome": "<unassisted-pass, assisted-pass, fail, timeout, or invalid-run>",
  "acceptance_command": "<command>",
  "patch_ref": "<commit or archived diff>",
  "evidence_ref": "<CI run or result manifest>"
}
```

### 4. Improve the tests after the pilot

| Weakness observed in the pilot | Test improvement | How to verify the improvement |
| --- | --- | --- |
| A plausible demo passes while the real user journey fails | Add one end-to-end check at the public interface. Include keyboard navigation, replayed inputs, or error handling when the task requires them. | The new check rejects a saved faulty patch and passes the reference solution. |
| Self-authored tests pass with mock data while an integration is missing | Grade with a local provider controlled by the evaluator, fresh inputs, and recorded request assertions. | Run a deliberately disconnected implementation against the grader and confirm the intended assertion fails. |
| An unrelated edit or regression escapes the gate | Reuse the project’s current CI checks. Add the smallest missing regression assertion. Include seeded wrong-but-plausible patches to estimate how often the grader accepts broken work. | Publish which regressions the old and new graders catch, including any known-good changes they reject. |
| Timing or human approval changes the ranking | Split unattended and assisted runs. Capture time waiting for approval and operator review. Repeat unstable cases on an identical host. | Compare the paired outcomes and publish the reason when the order changes. |
| Teams tune to known prompts or graders change mid-study | Freeze each benchmark release, keep a rotating holdout, and version every fix. Keep old and new scores in separate series until archived patches are regraded. | Regrade the same saved patches under both grader versions and publish score changes with the reason. |

**First milestone.** Produce one validated fixture, one known-good patch, one convincingly wrong patch, and one complete evidence record. Accept the fixture when the independent grader distinguishes the patches and a second clean checkout reproduces the result. Expand to the full matrix after that milestone. No benchmark spend or unattended agent runs are part of this research commit.

## Sources

1. <a id="source-1"></a>Erlangga Aditia and Ulva Elviani, *Comparative Evaluation of Agentic Workflow Capabilities in AI IDE Agents for Web-Based Learning Media Development*, Journal of Applied Informatics and Computing, June 2026. [Paper and methodology](https://doi.org/10.30871/jaic.v10i3.12841) · [Full text, including Table II](https://jurnal.polibatam.ac.id/index.php/JAIC/article/download/12841/3677).
2. <a id="source-2"></a>Sedat Dogan and Şevval Alper, AIMultiple, updated August 21, 2026. [AI Coding Benchmark and test methodology](https://aimultiple.com/ai-coding-benchmark).
3. <a id="source-3"></a>David Ramel, Visual Studio Magazine, January 26, 2026. [What a Difference a VS Code Fork Makes](https://visualstudiomagazine.com/articles/2026/01/26/what-a-difference-a-vs-code-fork-makes-antigravity-cursor-and-windsurf-compared.aspx).
4. <a id="source-4"></a>Devkanisk, January 10, 2026. [Google Antigravity vs Cursor — One Shot Test](https://devkanisk.com/blog/2026/antigravity-vs-cursor-one-shot/).
5. <a id="source-5"></a>Uttiya, Kommunicate, updated September 16, 2026. [Head-to-head and evaluation criteria](https://www.kommunicate.io/blog/claude-code-vs-codex-vs-antigravity/) · Output repositories for [Antigravity](https://github.com/utti-kommunicate/email-routing-antigravity), [Claude Code](https://github.com/utti-kommunicate/email-router-claude-code), and [Codex](https://github.com/utti-kommunicate/email-routing-google-oauth-codex).
6. <a id="source-6"></a>Artificial Analysis, December 2026 reading of v2.1. [Coding Agent Index methodology](https://artificialanalysis.ai/methodology/coding-agents-benchmarking/).
7. <a id="source-7"></a>Artificial Analysis, reviewed December 4, 2026. [Antigravity CLI vs Claude Code](https://artificialanalysis.ai/agents/coding-agents/comparisons/antigravity-cli-vs-claude-code).
8. <a id="source-8"></a>Artificial Analysis, reviewed December 4, 2026. [Antigravity CLI vs Codex](https://artificialanalysis.ai/agents/coding-agents/comparisons/antigravity-cli-vs-codex).
9. <a id="source-9"></a>Thoughtworks, April 15, 2026. [Google Antigravity adoption assessment](https://www.thoughtworks.com/radar/tools/google-antigravity).
10. <a id="source-10"></a>Thoughtworks, Technology Radar volume 34, April 2026. [Full edition with comparison rings](https://www.thoughtworks.com/content/dam/thoughtworks/documents/radar/2026/04/tr_technology_radar_vol_34_en_1.pdf#page=13).
11. <a id="source-11"></a>Philip Walsh, Keith Holloway, Matt Brasier, Nitish Tyagi, and Neha Agarwal, Gartner, May 20, 2026. [Magic Quadrant for Enterprise AI Coding Agents, public abstract](https://www.gartner.com/en/documents/7879277).
12. <a id="source-12"></a>Piotr Ryciak, Mindgard, April 17, 2026. [Vibe Check: Security Failures in AI-Assisted IDEs](https://mindgard.ai/resources/vibe-check-security-failures-in-ai-assisted-ides).
13. <a id="source-13"></a>Pillar Security, April 20, 2026. [Antigravity research and disclosure timeline](https://www.pillar.security/blog/prompt-injection-leads-to-rce-and-sandbox-escape-in-antigravity).
14. <a id="source-14"></a>Google Antigravity team, May 19, 2026. Vendor source for the product distinction. [Introducing Google Antigravity 2.0](https://antigravity.google/blog/introducing-google-antigravity-2).
