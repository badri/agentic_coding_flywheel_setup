# NTM Crash Course — verified on the flywheel VM (2026-06-07)

> NTM = "Named Tmux Manager": runs AI coding agents (Claude/Codex/Gemini) in tmux panes.
> Everything below was verified against the installed `ntm` + this box's tmux config.
> For any command's full flags: `ntm <cmd> --help`.

## Mental model (read once)

- A **session = a project**. `ntm spawn <name>` sets the agents' working dir to `projects_base/<name>`
  (e.g. `stacksweller` → `/data/projects/stacksweller`) — and that path is **also the Agent Mail project key**.
  ⇒ **Name the session exactly after the project directory.** A name with no matching dir breaks workdir + coordination.
- **Pane 1 = you** (a plain shell). **Panes 2+ = agents.**
- Detaching leaves agents running; only `ntm kill` (or a reboot) stops them.

---

## Preferred flow (my default)

`vps (mosh)` -> **plain tmux** (durable hub session) -> a **general Claude Code session** as the orchestrator -> drive **ntm** from there to spawn / brief / monitor worker agents.

- The tmux hub is the reboot-survivable home for the orchestrating Claude (detach with `C-a d`, reattach anytime). This is justified — it is NOT "raw tmux for multi-pane agent work."
- `ntm` is for the *workers* you fan out from the hub, not for the driver session itself.

## tmux survival kit  —  prefix is `C-a`, mouse is ON

> "I just want the Claude window fullscreen" → select its pane, then **`C-a z`**.

| Keys | Does |
|------|------|
| **`C-a z`** | **Zoom/unzoom current pane to fullscreen** (the focused-agent view) |
| click a pane | focus it (mouse is on) |
| `C-a ↑ ↓ ← →` or `C-a h j k l` | move between panes |
| `C-a o` | cycle to next pane · `C-a ;` = last pane |
| `C-a q` | show pane numbers, then press the number to jump |
| `C-a s` | session/window picker (tree) |
| `C-a d` | **detach** (agents keep running) |
| `C-a [` | scroll/copy mode (arrows/PageUp; `q` to exit) — or just mouse-scroll |
| `C-a x` | kill current pane (asks y/n) |
| `C-a c` / `C-a ,` | new window / rename window |

ntm-native alternatives to zoom:
- `ntm overlay <session>` — floating monitor over the panes; press **Enter/z on a pane to jump+zoom into it**, Esc to dismiss.
- `ntm bind --overlay` — bind **F12** to toggle that overlay.
- `ntm dashboard <session>` — full-screen interactive grid of panes.

---

## The daily loop (verified)

```bash
# 1. connect
vps                                              # mosh to the VM

# 2. spawn ONE worker (session name == project dir)
ntm spawn stacksweller --persona=implementer     # one implementer agent
#   ⚠ do NOT pass --cc=1 AND --persona together → that makes TWO agents (each adds one).
#   counts on spawn:  --cc=2  (2 Claude)  --cod=1 (1 Codex)  --gmi=1 (1 Gemini)

# 3. brief it (no filter = all agent panes)
ntm send stacksweller --file ~/handoff.md
ntm send stacksweller --file ~/handoff.md -c web/src/foo.tsx   # also inject a file as context

# 4. watch
ntm attach stacksweller        # then C-a z on the agent pane
ntm overlay stacksweller       # or floating monitor; Enter/z to zoom a pane
ntm dashboard stacksweller     # or grid view

# 5. detach, leave it running
#    press: C-a d

# 6. finish
ntm kill stacksweller --force  # --force = no confirm prompt (needed in scripts/SSH)
```

---

## Sending prompts — the gotcha that bit us

`--cc` behaves differently on `spawn` vs `send`:

- **`spawn --cc=1`** → **count** (one Claude agent). ✅
- **`send --cc=1`** → **variant filter** (an agent whose variant is literally "1") → `No matching panes found`. ❌

Correct `send` targeting:

| Goal | Command |
|------|---------|
| all agent panes (usual) | `ntm send <s> --file f.md` |
| all Claude agents | `ntm send <s> --cc --file f.md` |
| Claude agents of a variant/persona | `ntm send <s> --cc=opus --file f.md` |
| one specific agent by index | `ntm send <s> --agent 2 --file f.md` |
| same prompt to everyone at once | `ntm send <s> --broadcast --file f.md` |
| include the user pane too | add `--all` |

Find agent indices/names: `ntm mapping --session=<s>`  or  `C-a q` in the session.

---

## Monitor & inspect (no attach needed)

```bash
ntm list                      # all sessions (alias: ntm ls)
ntm activity <s>              # per-agent state: WAITING / working, velocity, duration
ntm health <s>                # agent health
ntm logs <s>                  # aggregated agent output     · ntm errors <s> = errors only
ntm grep <s> "<regex>"        # search pane output
ntm mapping <s>               # agent-name ↔ pane map
ntm get-all-session-text      # dump every pane as a markdown table
ntm interrupt <s>             # Ctrl+C all agents (stop a runaway; your shell pane is safe)
```

---

## Multi-agent / coordination

```bash
ntm spawn <s> --cc=4 --assign            # spawn 4 + auto-assign ready beads (bv triage)
ntm spawn <s> --cc=4 --assign --init-prompt='Read AGENTS.md first'
ntm assign <s>                           # assign ready work to idle agents
ntm add <s> --cc=1                       # add an agent to a LIVE session
ntm controller <s>                       # coordinator agent in pane 1 (prevents conflicts)
ntm send <s> --distribute                # auto-distribute bv work to idle agents
ntm spawn <s> -r full-stack              # recipe (ntm recipes list)
ntm spawn <s> -t red-green               # workflow template (ntm workflows list)
```
Built-in personas: `architect, implementer, reviewer, tester, documenter` (`--persona=name[:count]`).

---

## Quality-of-life

```bash
ntm palette                   # interactive command palette (TUI)
ntm bind --overlay            # F12 toggles the overlay monitor
ntm doctor                    # validate ntm ecosystem health
ntm cleanup                   # clear stale ntm temp files
eval "$(ntm shell zsh)"       # shell completion (add to ~/.zshrc)
```

---

## Gotchas (the ones that actually waste time)

1. **Session name must equal the project dir** under `projects_base` — else workdir + Agent Mail break. Avoid `proj--task` names unless that dir exists.
2. **`ntm kill` prompts** — use `--force` non-interactively (over SSH it silently aborts without it).
3. **`--cc=1` = count on `spawn`, variant-filter on `send`.** To brief the worker just use `--file` with no filter.
4. **`--cc=N` + `--persona` both add agents** → you get N+1. Pick one.
5. **After a reboot:** agent-mail takes ~60s to bind `:8765`; cm recovery-context needs `/data/tmp` (now auto-created at boot via tmpfiles.d, so the old `chdir /data/tmp` warning is gone).

---

## Full command index

`activity add adopt agents analytics approve assign attach audit beads bugs cass changes checkpoint
cleanup config conflicts context controller coordinator copy create dashboard deps diff doctor ensemble
errors extract get-all-session-text git grep guards handoff health history hooks init interrupt kernel
kill level list lock locks logs mail mapping memory message metrics models modes openapi overlay palette
personas pipeline plugins policy preflight profile profiles quick quota …`

Run `ntm <cmd> --help` for any of them.
