## Cursor Cloud specific instructions

This is a **documentation-only repository** — a collection of LeetCode algorithm study notes written in Chinese with Python and Go code snippets embedded in Markdown files. There are no services to run, no package managers, no build tools, and no automated tests.

### Repository structure

- `README.md` — Main index categorizing problems by algorithm type (recursion, backtracking, DP, greedy, sorting, etc.)
- `LeetCode题目/` — ~175 Markdown files, each documenting one LeetCode problem with solution explanations and code
- `算法总结/` — 10 Markdown files summarizing algorithm concepts (sorting, sliding window, DP, trees, etc.)

### Working with the code

- Code snippets (Python and Go) are embedded within Markdown fenced code blocks — they are not standalone source files.
- To validate a solution, extract the relevant code block from the `.md` file and run it with `python3` or `go run`.
- Python 3 and Go are the two languages used in solutions. Both are pre-installed in the Cloud VM.
- There is no lint, test, or build step for this repository.
