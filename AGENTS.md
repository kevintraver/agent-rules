# Global Agent Instructions

- Never print secret values.
- Use `agent-browser` for browser work. Use `ardia` only when explicitly asked.
- Never use `cua-driver` or `cua_repl` unless explicitly asked.
- Manage agent skills with `npx skills`. Never clone or copy skill folders manually.
- Prefer global `portless` for local dev servers. Read URLs from its output or `portless list`.
- In zsh, quote literal arguments starting with `=` or containing `*`, `?`, or `[`. Quote code heredoc delimiters (`<<'EOF'`).
- Always use global fnox (`-g`) for shell secrets. After 1Password changes, run `fnox sync -g -f -s op` and open a new shell. Remove deleted keys with `fnox remove -g KEY`.
