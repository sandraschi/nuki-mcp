# nuki-mcp

FastMCP 3.2 server for Nuki Smart Lock control via Home Assistant Bridge.

A tool to lock/unlock front door, buzz intercom opener, check battery
status, and execute multi-step entry sequences (buzz main door → unlock
apartment). Designed for Stroheckgasse, Vienna.

Requires Home Assistant with Nuki integration, HASS_URL and HASS_TOKEN.

Install docs: follow mcp-central-docs/standards/AGENT_INSTALL_REFERENCE.md


## Fleet rules: line endings and branches

- Line endings are LF only (UTF-8, no BOM); only `.bat` and `.cmd` keep CRLF. The repo's
  `.gitattributes` (`* text=auto eol=lf`) and `.editorconfig` enforce this; do not remove or
  loosen them. If a tool wrote CRLF, convert your own files back to LF before committing, and
  never commit a whole-file line-ending diff.
- One trunk: work on the default branch. Do not leave `agent/*`, feature or WIP branches behind.
  If a risky change needs isolation, use a short-lived branch or worktree, rebase it onto the
  trunk, merge it and delete it before you finish.
- Before pushing, `git fetch` and rebase onto the remote trunk. Never force-push the trunk.
- Full rules: `mcp-central-docs/templates/agent_kit/AGENTS.md` and
  `mcp-central-docs/standards/GIT_AND_GITHUB.md`.
