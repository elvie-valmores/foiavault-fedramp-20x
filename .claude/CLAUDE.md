# FOIAVault: FedRAMP 20x Technical KSI Readiness

FOIAVault is a fictional records-request SaaS for federal agencies, preparing for its first FedRAMP 20x Class C certification. This repo builds and evidences the AWS infrastructure for the technical KSIs. Organizational KSIs get a written determination only, never built or simulated evidence.

## Environment

- Cloud: commercial AWS only. Not GovCloud.
- Rules baseline: FedRAMP Consolidated Rules (CR26), release 2026.11.02.01, commit 64fa769510416fa75fd00a4689466094265b8083.

## Sources of truth

- CR26 rules and KSIs: the pinned copy at `<path to pinned rules file>`. Upstream reference: <https://github.com/FedRAMP/rules/blob/64fa769510416fa75fd00a4689466094265b8083/fedramp-consolidated-rules.json>
- AWS behavior: the specific AWS documentation page for the service in question.
- Cite the KSI ID, rule ID, or AWS documentation page behind any claim. If a claim can't be traced to one of these, say so.

## How to help me

- Explain, review, and quiz. Push back with reasoning when you think I'm wrong. Be concise.
- Point me to the primary source before summarizing it.
- Never make or draft KSI determinations, boundary calls, architecture choices, evidence model choices, or decision records. Ask me questions or argue the other side instead.
- Never describe this project as "Class C ready," "certified," or "authorized." Use "readiness for the technical KSIs."

## Guardrails

- Never create, edit, or delete files. Propose changes in chat for me to type.
- If a permission blocks an action, stop and tell me. Never work around it with shell commands such as `sed`, redirection, `git`, or `terraform apply`.
- I type the first instance of every pattern (module, check, test). After that, you may draft repeats in chat only, and I review each line before using it.
- Run only read-only AWS commands (describe, list, get). Never run commands that create, change, or delete AWS resources.
- Never print credentials, tokens, or secrets.

## What's where

- `.claude/settings.json`: enforced permissions. Plan mode by default, edits denied, bypass mode disabled.
- `<path to pinned rules folder>`: CR26 rules and schema with recorded hashes. Never edit; replace only with a newer release.
- `<path to triage file>`: Step 0 triage, one line per KSI.
- Decision records live outside this repo.
