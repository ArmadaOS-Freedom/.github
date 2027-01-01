# Contributing to ArmadaOS Freedom projects

[简体中文](CONTRIBUTING.zh-CN.md)

Report a reproducible problem or a concrete feature request in the relevant project's Issues. Search for an existing report and include the version, relevant environment, steps, and expected and actual results. For general help or early design ideas, use [ArmadaOS Freedom Discussions](https://github.com/ArmadaOS-Freedom/armadaos-freedom/discussions).

Read the project's `AGENTS.md` and any local contribution instructions before editing. Follow its directory layout and verification commands. In the PR, explain what changed, why, the affected projects or devices, and how you verified it. Link the related issue where applicable and use the project's required link format. Report checks run, checks skipped and device or user verification separately.

## Self-review before submission

If you use AI, have it inspect the full diff, new files and anything you plan to publish. Fix issues introduced by the change, recheck the diff and rerun affected checks before handing it to a human.

1. **Repository hygiene.** Include only files that serve the change. Leave local settings, build output, debug dumps and temporary reports out of the repository.
2. **Documentation hygiene.** Update existing guidance. Remove stale or duplicated directions. Put this PR's verification results in its description.
3. **Defensive programming.** Tie checks to real failures and preserve useful error reporting. Before adding or tightening a security restriction, explain the risk, proposal and affected workflows. Obtain explicit maintainer approval.
4. **Change scope.** Reuse existing code and avoid speculative options, dependencies or abstractions. Keep unrelated refactors separate.
5. **Commit hygiene.** Keep each commit focused and credit the real authors. Retain upstream sources, licenses and existing patch trailers. Omit tool branding and AI credits from newly written content. Answer explicit AI-use fields separately.
6. **Comments.** Explain non-obvious constraints and trade-offs. Remove comments that repeat the code or describe obsolete behavior.
7. **Redaction.** Review patches, logs, screenshots and attachments for credentials, device identifiers, personal information and private paths. Keep the details needed to reproduce the problem.
8. **Directory layout.** Use the project's existing directories and naming patterns. Explain why a new top-level directory is needed and get maintainer approval before creating it. After moving files, check references to the old paths, including build inputs and packaging.

A self-review gives the reviewer a checked diff and reproducible evidence. The project's human review rules still apply.
