# Prism MCP client

Run `prism` as the stdio MCP command. It connects to Prism's remote service.
Run `prism login` in a terminal to open Q Division sign-in in your browser.
If the browser cannot open automatically, open the displayed link. The CLI verifies
the loopback callback and exchanges the short-lived Q Division token for a Prism
session; the Q Division access token is never saved. `prism login --legacy` keeps
the previous Prism sign-in method available.

Signing in lists this computer on your Q Division account page
(auth.qdivision.one/account) by name. The name is the computer's name (macOS
ComputerName, else the hostname), is shown as display text only, and is sent only
in the sign-in code exchange. `prism login` prints
`This computer will be listed on your Q Division account as "<name>" (change it with --machine-name).`
to stderr first. Change it with `prism login --machine-name "<name>"` or the
`PRISM_MACHINE_NAME` environment variable (the flag wins); `--machine-name ""`
sends no name. Names are trimmed, limited to 80 characters and 256 bytes, and
stripped of control characters.

The
transport reads your credential from `~/.prism/auth.json` or `PRISM_AUTH_TOKEN` on each request.
An expired, revoked or other-product credential returns a specific sign-in error.
Reconnect after signing in. The client keeps your credential on service outages.

This package contains no backend Python, corpus access key or local execution
mode. Network failures and uncertain writes are reported and never replayed.
MCP results include `_meta["qdivision.one/backend"]`. Error messages and status
lines identify the responding backend. `backend=none` means no backend answered.

Distribution uses the owner-gated release in the public Prism MCP repository.
Candidate builds are held in the private Prism quarantine.
