# Global Agent Instructions

- Never print secret values.
- Use `agent-browser` for browser work.
- In T3 Code, prefer `preview_*` over `agent-browser`.
- Never take over my mouse, keyboard, or desktop without explicit permission.
- Install and manage agent skills with `npx skills`.
- Use global `portless` for local dev servers.
- In zsh, quote literal arguments starting with `=` or containing `*`, `?`, or `[`.
- Use global fnox (`-g`) for shell secrets. To refresh from 1Password, run `fnox sync -g -f -s op` and open a new shell.
