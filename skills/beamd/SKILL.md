---
name: beamd
description: Share a locally running app at a public HTTPS URL with the Beamd CLI. Use when the user wants a preview or share link for a local dev server, needs to test webhooks or OAuth callbacks against localhost, wants to open the app on a phone or another machine, or mentions beamd, a tunnel, or a public URL for localhost.
---

# Beamd

Beamd turns a local port into a stable public HTTPS URL. One login covers the
user's personal workspace and any team workspaces they belong to. Every command
below takes `--json` and prints exactly one JSON value, so parse that instead of
scraping text.

## 1. Check the CLI and the login

```bash
beamd version
beamd whoami --json    # {"loggedIn":false} means there is no login yet
```

- **Not installed:** ask the user to run `npm install -g @beamd/cli`. For a
  one-off without installing, prefix commands with `npx @beamd/cli@latest`.
- **Not logged in:** ask the user to run `beamd login`. It opens a browser so
  they can approve this machine, which a person has to do. Wait for them to
  confirm, then continue.
- To prove the credentials work against the server without opening a tunnel:
  `beamd check --json` returns `{"ok":true,...}`.

## 2. Open a tunnel

Start the dev server first (as a background process), then:

```bash
beamd open 3000 --as web -d --json
# {"url":"https://...","name":"web","port":3000,"slug":"...","baseDomain":"..."}
```

- `-d` hands the tunnel to Beamd's background agent and returns immediately.
  Without it, `open` holds the terminal until interrupted.
- Give the user the `url` field exactly as printed. Never build a Beamd URL
  yourself.
- `--as` sets the subdomain label (one lowercase DNS label). It defaults to the
  port. When several copies of a project run at once (worktrees, branches), use
  `--from worktree` or `--from branch` so each gets its own URL.
- If the repo has a `beamd.yaml` with `services:`, open a service by name:
  `beamd open api -d --json`.
- Check `beamd list --json` first and reuse a tunnel that already points at the
  right port instead of opening a duplicate.

## 3. Dev servers that reject the tunnel host

Vite, Next.js and similar dev servers can refuse requests for an unknown Host
(Vite says "Blocked request. This host is not allowed"). Use `beamd run`, which
starts the command with `PORT`, `HOST` and `BEAMD_URL` set, adds the allowed-host
settings and `--port` for frameworks that ignore `$PORT`, and tears everything
down when the command exits:

```bash
beamd run web --json -- npm run dev
```

`run` stays in the foreground for as long as the dev server runs. Start it as a
background process and read the first line of stdout for the JSON with the `url`.

## 4. List and close

```bash
beamd list --json    # [{"name":"web","port":3000,"url":"https://...","healthy":true}]
beamd close web
```

Detached tunnels keep running after you finish. When the user is done with a
link you opened, close it, unless they asked to keep it up. Leave tunnels you
did not open alone.

## 5. Team workspaces

Tunnels land in the login's default workspace, which is the personal one unless
the user changed it.

- `beamd orgs --json` lists the workspaces this login can use, as of the last
  `beamd login`. If a team the user just joined is missing, they need to run
  `beamd login` again.
- `--scope <team>` on `open` or `run` puts that tunnel in a team workspace.
- `beamd default <team>` changes the default. It is the user's setting, so ask
  before changing it.
- `beamd link --scope <team>` writes a `beamd.yaml` that pins the repo to a
  team. It holds no secrets and is meant to be committed.

If it is unclear which workspace a tunnel belongs in, ask. Do not guess.

## 6. CI and headless agents

Where no person can log in, use a workspace API key. A workspace admin creates
one in the Beamd dashboard under API Keys. Put it in a config file and pass it
to every command:

```yaml
# beamd-ci.yaml
server: <edge address>
token: <workspace API key>
```

```bash
beamd open 3000 --as ci -d --json --config beamd-ci.yaml
# or: BEAMD_CONFIG=beamd-ci.yaml beamd open 3000 --as ci -d --json
```

Never print, log or commit an API key.

## 7. Troubleshooting

- `{"error":"bad gateway"}` from the public URL: nothing is answering on the
  local port. Start or fix the dev server, then retry.
- `beamd status --json` shows the account, workspace, background agent and
  connection state.
- After a new `beamd login`, `beamd reload` restarts the background agent with
  the fresh credentials. It drops detached tunnels, so reopen them afterwards.

## MCP

If the Beamd MCP server (`beamd mcp`) is already configured, its tools
(`expose_port`, `list_tunnels`, `remove_tunnel`, `whoami`) do the same things as
`open -d`, `list`, `close` and `whoami`. Use whichever is available.
