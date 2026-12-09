# Repository Guidelines

## Scope
Work only on CarePilot AI. Read git status, PLAN.md, codex-evidence/README.md and the local handoff when available. Keep this solo project independent. Use original scenarios, code and tests. Never pull materials from sibling projects. Keep credentials, private conversations and real customer records out of Git.

## Development
Explain each requested stage and its acceptance criteria. Wait for Jeevan's build command before implementing. Keep changes within the requested task. The proposed layout separates backend/, frontend/, tests/, docs/ and .github/workflows/. No framework or build command has been selected. Record exact install, run and test commands in README.md once verified on a clean checkout.

## Style and testing
Use descriptive names, consistent formatting and small functions. Name tests after observable behaviour. Cover ordinary cases, ambiguous requests, missing evidence and human review. Record failures and fixes. Verify the complete demo before shipping.

## History and evidence
There is no prior commit convention. Propose short descriptive commits on main and obtain authorization before committing or publishing. If using pull requests, describe the change, tests and remaining risks. Record real Codex use, rationale, observed outcomes and artifact references during each stage. Mark unavailable settings explicitly. Update .local/HANDOFF.md after each session. Review all public evidence for sensitive content.

## Git workflow

Track AGENTS.md, the evidence pack, tests, source, dependency locks and reproducible release instructions. Example subject: Test escalation when policy evidence is missing.

1. Verify the repository root, main branch, status and existing changes. Run relevant checks. Respect authorship, reuse permissions and required disclosures.
2. With commit authorization, stage only reviewed paths. Inspect git diff --cached, git diff --cached --check and staged filenames, including binary sizes and possible secrets. Commit only intended changes. Never backdate, fabricate evidence or rewrite history to mask reuse.
3. Push only with publication authorization. Verify origin belongs to this project, fetch and check divergence. Stop on unexpected history. Use git push -u origin main for the first push and git push origin main thereafter. Never force push.
4. Verify the remote main hash against local HEAD and report status. Ignored files remain local only if never tracked. Review public content before every push.
