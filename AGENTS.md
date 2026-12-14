# Global Agent Instructions

- Never print secret values.
- Use `agent-browser` for browser work. Use `ardia` only when explicitly asked.
- Never control my desktop or change settings through the GUI without explicit permission.
- Manage agent skills with `npx skills`.
- Use global `portless` for local dev servers.
- In zsh, quote literal arguments starting with `=` or containing `*`, `?`, or `[`.
- Use global fnox (`-g`) for shell secrets. To refresh from 1Password, run `fnox sync -g -f -s op` and open a new shell.
