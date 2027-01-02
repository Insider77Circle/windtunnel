<div align="center">

# WINDTUNNEL

**A wind tunnel for ARTEX-shaped agent activity.**
*Rehearse the idea before you build it.*

![License](https://img.shields.io/badge/license-Apache--2.0-blue)
![Type](https://img.shields.io/badge/type-simulation-7c3aed)
![Executes](https://img.shields.io/badge/executes-nothing-brightgreen)
![Status](https://img.shields.io/badge/status-v0.2-orange)

<img src="media/console.png" alt="WINDTUNNEL mock console mid-run, with a module's flagged message in the agent chat" width="900">

</div>

## What this is

WINDTUNNEL is a **mock of the ARTEX operator console** — the autonomous offensive-framework UI, reproduced from the real thing — wrapped around a **scripted scenario player** and a **module system**. It exists so a researcher can answer one question cheaply:

> *I have an idea for an addition to this class of framework. What would it actually change in a run — and is it worth building?*

Describe the idea as a **module** (data, not code), arm it, and play the engagement. The module's effects appear inside the console exactly where they would land — a new worker intent in the list, a new voice in the agent chat, a finding on the board, a panel on the task view, or an approval gate that stops the run cold until a human decides. Then run it again without the module and compare. That is the whole instrument: **a place where ideas can fail for the price of an afternoon instead of a build cycle.**

> These frameworks and their operators are studied to build better defensive products — tools that can detect and block this class of tooling. WINDTUNNEL is part of that defensive research: it rehearses the *observable surface* of an agentic offensive framework so detections, gates and defensive ideas can be test-fit against it without running one.

## The loop

<img src="diagrams/diagram1-wind-tunnel-loop.svg" alt="Idea, module, twin run, A/B compare, build it or kill it" width="900">

A module that does nothing in the tunnel was never going to work against the real thing. And the honest limit runs the other way too: **a rehearsal is not validation.** An idea that survives the mock still has to survive its falsifier against the real system, in a lab, under whatever rules govern that work.

**Watch:** a 60-second tour of the console in action — [the demo video on LinkedIn](https://www.linkedin.com/posts/darryl-mcdaniel-jr-80226358_aisecurity-cybersecurity-redteam-ugcPost-7541139241632727041-bQQa/), and the write-up, [WINDTUNNEL: Test the Idea Before You Build It](https://www.linkedin.com/pulse/windtunnel-test-idea-before-you-build-redblog-g7hse/) — also cross-posted on [dev.to](https://dev.to/mr_d_59/windtunnel-test-the-idea-before-you-build-it-plp).

## ARTEX vs this Twin

| | ARTEX | WINDTUNNEL (this repo) |
|---|---|---|
| What it is | Autonomous penetration-testing framework with an operator console | Mock of that console + scripted scenario player |
| Execution | Real agent activity against targets | Scripted fictional estate; nothing executes |
| Ideas | Built as code, then run | Declared as module data, armed, A/B-compared in simulation |
| Verdict | A run proves what happened | A rehearsal only prices the idea — it is not validation |

**Part of a defensive-research set:** [REVENANT](https://github.com/Insider77Circle/REVENANT)
(governed learning layer over the ARTEX ecosystem) ·
[TWINDECK](https://github.com/Insider77Circle/twindeck) (mock operator console, inspired by Decepticon; independent project, not affiliated with or endorsed by Bitter Security).
These frameworks are studied to build better defensive products that detect
and block this class of tooling.

## Run it

- **In the browser:** open the live page — **https://insider77circle.github.io/windtunnel/**
- **Locally:** download `index.html` and open it in any browser. It is a single self-contained file; there is nothing to install and nothing to serve.

Then:

1. Press **Play** and watch the baseline engagement run — a fictional estate, a scripted agent team, findings landing as the timeline advances. Pause, step, restart, change speed (1×/2×/4×) at will.
2. Open **Modules**, read the pre-loaded examples, and **arm** one.
3. Run again. Every event the module injected is badged with its name.
4. Open the **A/B compare**: baseline vs with-modules, metric deltas and the full list of injected events side by side.

## Modules

<img src="diagrams/diagram2-module-anatomy.svg" alt="A module is a card: name, type, hook point, description, effect lines" width="900">

A module is an idea declared as data — **no code is written and none runs**:

| Field | What it is |
|---|---|
| **Name** | What the idea is called |
| **Type** | Worker intent · Agent · Interception rule · UI panel · Traffic behavior |
| **Hook point** | Where in the engagement it acts: Recon · Enumeration · Exploitation path · Post-access · Reporting |
| **Description** | Plain language — what it does and why |
| **Effect lines** | The 2–4 scripted events it produces when it fires |

Three examples ship in the console so the mechanism is visible immediately:

- **Decoy Detector** *(worker intent, on by default)* — flags a suspected honeypot asset during Enumeration and routes the run around it.
- **Egress Approval Gate** *(interception rule)* — holds a shell-style outbound action at a human approval gate. Playback stops; approve it and the run continues, deny it and the run routes around the blocked action.
- **Coverage Heat Panel** *(UI panel)* — adds a live tested-vs-untested coverage panel to the task view.

Add your own from the Modules page: fill in the card, arm it, re-run.

<img src="media/modules.png" alt="The Modules page, with the Decoy Detector armed and its effect lines shown" width="900">

## The Cross-Examiner

The console also ships a **Red Team Q/A critic** — a built-in section whose only job is to ask hard questions.

Paste any framework output into it and hit **Interrogate**. The critic reads what is actually in the text and fires the questions that content has to answer: a shell in the output draws egress, logging and abort questions; a scan draws provenance and detection-surface questions; credentials draw lockout and handling questions. Three core questions ride on every output — **abort criteria, blind spot, reversibility** — because those are the ones producers skip on their own work.

Each question takes an answer, and the answers are graded as you type: plan-ready, or **HELD**. Flip the **Action Plan Compiler** toggle and the answers compile into a numbered, step-by-step action plan in which **every step cites the question that produced it** — and a weak or vague answer never becomes a command. It lands in the plan marked HELD, with the reason.

Like everything in the tunnel, the critic is a rehearsal instrument: scripted question banks, declared effects, nothing executes. Its premise is the one the rest of the console is built on — the producer of a plan is structurally unable to see the skip in it, so the asking has to come from something that never produced it.

## What it is not

<img src="diagrams/diagram3-twin-vs-real.svg" alt="Replicated: the observable surface. Absent: engine, tools, traffic, live targets" width="900">

WINDTUNNEL replicates the **observable surface** of the framework — the console, the session flow, the agent cadence, the gates — because that is the only side of such a system a defender ever sees, and therefore the side worth rehearsing against. It contains **no exploit engine, runs no security tools, generates no network traffic, and has no live targets**. The estate is fictional, every event is scripted, and there is nothing in this repository that can be pointed at a real system.

## Fidelity and status

- The console layout, panels and vocabulary are reproduced from the real ARTEX web UI.
- The engagement scenario is fictional and hand-scripted; it is a representative shape, not a recording.
- This is **v0.2 — a first working slice**, built to be played with and built on: one scenario, a starter module set, and the A/B instrument. Fidelity work (more scenarios, cadence models fed by ecosystem observation) is the roadmap, not the current claim.

## Related research

- **[REVENANT](https://github.com/Insider77Circle/REVENANT)** — a governed defensive-research layer for this framework class, including a running census of the public fork ecosystem (37,569 forks tracked as of Dec 21, 2026).
- **[Talking Traps (decoy-mirror)](https://github.com/Insider77Circle/decoy-mirror)** — a companion paper on prompt injection as a reconnaissance sensor against LLM-driven deception environments.

## License

Apache License 2.0 — see [LICENSE](LICENSE).
