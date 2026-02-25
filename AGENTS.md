# AGENTS.md

## Cursor Cloud specific instructions

This is a **documentation-only repository** — a collection of LeetCode problem solutions and algorithm study notes written in Markdown (Chinese language). There are no services, no build system, no dependency files, and no CI/CD pipeline.

### Repository structure

- `README.md` — Main index categorizing problems by algorithm type (recursion, backtracking, DP, etc.)
- `LeetCode题目/` — 150+ Markdown files, each containing a LeetCode problem solution with inline Python/Go code
- `算法总结/` — ~10 Markdown files summarizing algorithm categories (sorting, DP, sliding window, recursion, etc.)

### Running inline code

Solutions are written in Python 3 (primary) and Go (secondary), embedded as fenced code blocks inside `.md` files. To test a solution, extract the code from the Markdown and run it with `python3` or `go run`.

### Previewing documentation

To render the Markdown with GitHub-flavored styling, use `grip`:

```
pip3 install grip
grip /workspace 0.0.0.0:6419
```

Then open `http://localhost:6419/` in a browser.
