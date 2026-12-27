<!-- Org default. Below is trantor-org/trantor .github/pull_request_template.md verbatim; no check reads this file, so copy the base here when it changes. -->

### Problem

<!-- Agent: Everything above the first drop-down is the summary, for a reader who has forgotten the task and will not read the code. Your part of it is 300 words at most; move detail into a drop-down. No board or code name, coined noun or state shorthand they would have to look up.
Problem: what was wrong, in plain sentences. -->
[Agent Summary Here]

### Scope of this PR

<!-- Agent: What this pull request solves, and what it leaves. -->

### What changed

<!-- Agent: Plain bullets, one change in behaviour each, with no file name. A computer science term is fine where it is the exact word. The technical account goes in "How it works, in detail".
At most one picture, here after the bullets, and only when the change alters how parts call each other: a Mermaid flow diagram. Mark the changed parts with an outline, never a fill.
A real risk or a breaking change goes next: "> [!WARNING]" on its own line ("> [!CAUTION]" when it touches live state or data and is hard to undo), then "> **Marked risky: <reason>**" and what could break. No risk: write nothing.
A question only the reviewer can answer goes next: "> [!IMPORTANT]" on its own line, then "> <question>". Nothing to decide: write nothing. -->

**Read by hand:** <n> hunk, <n> lines. It is in the drop-down below.

---

<details><summary><b>Read by hand</b> · <why it needs a person></summary>

<!-- Agent: The hunk worth reading closely, as a ```diff snippet of at most 10 lines, never a comment, docstring or test hunk, with a sentence on what goes wrong if it is wrong. Or "Nothing unusual." -->
[Impact Analysis Here]

<sub>✍️ Chosen by the agent.</sub>

</details>

<details><summary><b>How it works, in detail</b> · <one line></summary>

<!-- Agent: The technical account: how the system got here, the mechanism, and one real case with its numbers. Gloss each internal name or acronym on first use. For a changed CLI command, public function or query, one fenced block holding BEFORE then AFTER, each the call as made and what it returns. End with a bullet each for the spec, milestone and ADR. -->

<sub>✍️ Written by the agent.</sub>

</details>
