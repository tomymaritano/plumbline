# Archify Evidence (optional)

[Archify](https://github.com/tt-a1i/archify) has a static Code Analysis that measures function complexity, import cycles and file size across a repository, and compares two commits. Plumbline does not need it and does not run it. When its output already exists, it tells the funnel where to read first. It never decides a flag.

Use this file only when the user has Archify output, or asks for it. If neither, skip it: the funnel works the same without it.

## Getting the output

This skill only reads files and runs `git`. If there is no output yet, give the user this command in one line; do not run it from here:

```sh
node <archify>/bin/archify.mjs code-analysis check <repo-or-subdir> --language <ts|py|java|go|rust|c|cpp> --fail-on never --out <dir>
```

The output is `<dir>/findings.json`. `<archify>` is the installed skill directory (for Claude Code, often `~/.claude/skills/archify`). Each finding in `findings.json` under `diagnostics[]` carries `id`, `code` (the rule), `severity`, `message`, `subject` (file, function, line) and `evidence`.

## Which rules to use

Archify's rules measure different things than their names suggest. Use them as follows:

| Rule (`code`) | What it measures | Use in Plumbline |
|---|---|---|
| `complexity/function` | Cyclomatic complexity and nesting of one function | **Use.** A Phase 1 lead for cognitive load. Read the function before calling it a flag: a long dispatch on one value can be inherent. |
| `coupling/import-cycle` | A module-scope import cycle between files, with a possible partial-initialization read | **Use.** A Phase 2 lead for **module-boundaries**. Check the source first: a cycle broken by a deliberate late import, with a comment saying why, is a decision, not a flag. |
| `coupling/concentration` | File length over a threshold (1500 lines by default), or one module holding most of the code | **Weak.** A file to read with **deep-modules** in mind. Size alone is not shallowness. |
| `coupling/hub`, `coupling/cycle`, `coupling/internal-leak` | Dependencies between Archify's modules (folders) | **Only with a module configuration that matches the project.** In a single-package layout (everything under `src/`), Archify folds the whole package into one module and reports it as a hub, a cycle and a leak. Those are artifacts of grouping, not findings. |

## How it enters the funnel

- **Phase 1 (Complexity Triage):** rank targets by the `complexity/function` warnings and the `coupling/import-cycle` findings in the reviewed scope. High-traffic code first, as the complexity formula says. Read each target; Archify's number is why you opened the file, not the finding.
- **Phase 2 (Structural Review):** an import cycle that is not deliberate points at a boundary drawn around steps instead of knowledge. Trace it with **module-boundaries**.
- **Report:** cite the Archify finding id next to the Plumbline flag it led to, as evidence. A flag left with a reason stays left even if Archify keeps reporting it.

`code-evolution` reads the two-commit output on its own; its Review Process says how.

