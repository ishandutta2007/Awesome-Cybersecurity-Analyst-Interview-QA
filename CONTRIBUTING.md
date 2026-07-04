# Contributing

Thanks for helping grow this resource! A few simple rules keep quality high, consistent, and responsible.

## Adding a new question

1. Pick the right topic file under `topics/`. If none fit, propose a new file in your PR description.
2. Follow this exact format:

```markdown
### Q: <question, phrased the way an interviewer would ask it>

**Answer:**
<Concise, correct, interview-ready answer. Prefer 3–8 sentences or a short structured
list over a wall of text. Include a command, log snippet, or short code example only
if it genuinely clarifies the answer.>

**Follow-up:** <one likely follow-up question an interviewer might ask next, optional>

<details>
<summary>Difficulty & tags</summary>

`Difficulty: Easy | Medium | Hard` · `Tags: e.g. siem, mitre-attack, tls`

</details>

---
```

3. Keep answers **interview-length**, not textbook-length. If it wouldn't fit in a 2–3 minute spoken answer, trim it.
4. No duplicate questions — search the topic file first.

## Responsible content policy

This repo is a **defensive security education** resource. Please:
- Keep attacker-technique explanations at the **conceptual/detection level** (how it works, how to spot it, how to respond) rather than step-by-step offensive tooling instructions or working exploit code.
- Do not submit live exploit code, malware samples, real credentials, or real vulnerable target information.
- Frame penetration testing / red team content around **authorized, legal engagements** only.

PRs that read as offensive how-to guides rather than interview-prep/defensive content will be asked to revise before merging.

## Style

- Use `**bold**` for key terms, not whole sentences.
- Code/command examples should be valid (Python, Bash, or standard tool syntax like Splunk SPL/KQL) and clearly illustrative, not copy-pasted from a real incident.
- Avoid opinionated claims presented as fact (e.g., "tool X is always better than tool Y") — frame trade-offs instead.

## Opening a PR

- One topic file per PR where possible, to keep reviews fast.
- Briefly describe what you added/changed in the PR description.

## Reporting an issue

Found a wrong, outdated, or unsafe answer? Open an issue tagged `correction` with the question text and a brief explanation, or submit a PR with the fix directly.
