# Development Guide

[Issue tracking](ISSUE_TRACKING.md) records the internal tracker,
GitHub issue mappings and recovery status.

Internal design and planning documents for `pytest-receptor`. Public
documentation lives in `docs/`.

## Read this first

If you are picking the project up, read in this order:

1. **`roadmap_to_1.0_publication.md`** — exact resume point and checklist from
   the paused release candidate through GitHub, PyPI, `uibcdf` conda, and the
   automated pytest community plugin report. Start here.
2. **`release_1.0_readiness.md`** — architecture gates and their evidence.
3. **`audit_action_register_2026-07-17.md`** — the complete work queue. Every
   task in the project has an identifier here.
4. **`scope_0.6.md`** — the accepted design of the current renderer and its
   reliability floor.
5. **`critical_audit_2026-07-17.md`** — why the plan looks the way it does.

If you are here because you are piloting the receptor on another project, read
**`molsysmt_pilot.md`** instead; it is written for you and assumes none of the
above.

Everything else is reference material for work that comes later.

## Documents

| Document | Kind | Status |
| --- | --- | --- |
| `roadmap_to_1.0_publication.md` | Release roadmap | **Active resume point.** Ordered gates, commands, stop conditions, and evidence required to publish the same 1.0.0 commit on GitHub, PyPI, and `uibcdf` conda, then verify pytest's automated community listing. |
| `scope_0.6.md` | Plan | **Historical authority for the current renderer.** Defines the objective function, reliability floor, output design, and 0.6 acceptance criteria. |
| `audit_action_register_2026-07-17.md` | Queue | **Live.** 43 identified items with severity, release, phase, and status. The single place where nothing may be missing. |
| `critical_audit_2026-07-17.md` | Assessment | Historical record, still accurate. The 2026-07-17 read-only review that found the correctness defects. Not updated as items are fixed; the register tracks that. |
| `evidence_preserving_architecture_proposal.md` | Proposal | Post-0.6 reference. Its ambition is intact but its sequencing was superseded by `scope_0.6.md`. See the header note in that file. |
| `pytest_reportlog_gate_decision_2026-07-22.md` | Decision | **Current.** Resolves the canonical-artifact gate: bespoke event model, not `pytest-reportlog`, with reasons measured against its actual output. Its decision now underlies the local `events@1` implementation. |
| `trust_and_adoption_criteria.md` | Criteria | Post-0.6 reference. Adoption levels, trust invariants, promotion gates, and the MolSysMT dogfooding program. |
| `release_1.0_readiness.md` | Dashboard | **Live.** Maps the accepted 1.0 criteria to executable evidence. Publication execution now lives in `roadmap_to_1.0_publication.md`. |
| `pypi_release.md` | Runbook | **Current.** Official pytest discovery/listing rules, Trusted Publishing setup, immutable-release checks, and the exact 1.0 PyPI procedure. |
| `python_ecosystem_policy_adoption.md` | Local decision | **Current.** Provider self-test and support-library applicability decisions under MolSysSuite policy. |
| `smonitor_and_molsyssuite_integration.md` | Exploration | Post-0.6, gated. Not an accepted contract. Nothing in it may be implemented before the extension protocol is designed against a neutral dummy producer. |
| `molsysmt_pilot.md` | Brief | **Active.** What the MolSysMT team needs in order to run the receptor on their suite, what we need back from them, and what the plugin does not do yet. |
| `for_collaborators.md` | Onboarding | **Active.** A short, portable note for a new collaborator in a consumer repo: how to run the receptor, that it is pre-1.0, and how to report anomalies and proposals. Meant to be copied into or linked from a consumer repo's devguide. |
| `pending_bugs/` | Inbox | **Active.** Untriaged defect reports. A disagreement with pytest about a run's outcome jumps the queue. |
| `resolved_bugs/` | History | Issue-backed fixes and indexed pre-protocol register evidence, kept with their resolution and reproducer. |
| `pending_proposals/` | Inbox | **Active.** Untriaged design input from pilots and other projects. Everything here is either given a register identifier or moved to `superseded_proposals.md`. |
| `resolved_proposals/` | History | Issue-backed decisions and indexed pre-protocol register evidence. The counterpart to `resolved_bugs/`. |
| `superseded_proposals.md` | History | Rejected and replaced proposals, preserved with the reason each was dropped. Includes the original development guide verbatim. |
| `prior_art_2026-07-19.md` | Survey | **Current.** The two other plugins with the same thesis, what they do and do not do, measured rather than read. Includes where we are *not* better, and the decision not to publish a comparative benchmark. |
| `original_issue_in_pytest.md` | History | The upstream pytest feature request that started the project. See the header note for which parts no longer hold. |

## Release model

| Release | Meaning |
| --- | --- |
| 0.6 | Correctness floor plus the agent renderer. Reliable, but the output format may still change. |
| 0.7-0.9 | Format stabilization driven by real use, plus delta mode. |
| 1.0 | Output format frozen, validated against a large real suite. |

The output format is this plugin's public API, so 1.0 is deliberately held until
dogfooding has had a chance to change it. A 0.x number communicates that the
format may move — never that a run may be lost. The reliability floor applies in
full from 0.6.

## Branches

| Branch | Why it exists | When it may go |
| --- | --- | --- |
| `main` | The project. | — |
| `event-model-v0.5` | A parallel implementation that was on `origin/main` until 0.6 replaced it. Preserved rather than deleted; five things were salvaged from it, three of them after it had been declared exhausted. | Only when all three conditions in [`salvage_from_event_model_branch.md`](salvage_from_event_model_branch.md) hold. Not on a date. |

## Conventions

- Open the owning GitHub issue before a bug or proposal report and use
  [`reporting_protocol.md`](reporting_protocol.md) for the template, offline
  validation and generated indexes. The register remains a complementary
  release work tracker, not the issue identity.
- Superseded proposals move to `superseded_proposals.md`. They are not deleted;
  knowing why an idea was rejected is worth keeping.
- Input from outside the project lands in `pending_bugs/` (defects) or
  `pending_proposals/` (design), and is triaged into the register at release
  planning.
- Documents record decisions and evidence. Progress is tracked by status in the
  register, not by rewriting the assessments.
