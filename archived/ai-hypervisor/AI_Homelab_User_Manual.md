# AI Homelab – Quick User Manual

Final edition 21 Nov 2026 · companion to `local_ai_hypervisor_complete_setup_guide.md` (build steps, all fixes, Appendix B = every known error) · this file = daily operation

> **Conventions.** `host` = your normal desktop user (the trusted side). `aihv` = the sandbox user the agents run as. `host$` and `aihv$` in a heading tell you who types the command. Nothing in this manual contains a password or token; the places where they live are listed in section 12.

---

## 1. What this is, in one minute

A local AI "company" on your Fedora PC. **You are the board**: you decide, the agents work.

* **Amaterasu** (CEO, the hypervisor) takes your goals and delegates.
* **Sugawara** researches (SearXNG), **Izanami** knows your notes and Wikipedia, **Izanagi** writes code (in a no-network sandbox, via Gitea pull requests), **Ame-no-Uzume** watches security (Prometheus, audit log).
* All of them run as the restricted Linux user **`aihv`**. They can only reach what the firewall allows, and every important action needs your approval or can be stopped by you instantly.
* One GPU (RTX 3070) serves one model at a time. Work is queued, not parallel.

```
 You ── desktop (Paperclip, Herdr) ── phone (ntfy) ── voice (wake word + hotkeys)
          │                              │                    │
  ┌───────▼──────────────────────────────▼────────────────────▼────────────┐
  │ TRUSTED (host / root)  Ollama (GPU) · broker (approvals, STOP, ntfy)  │
  │  aihv-kill · exporter · voice client · Kiwix · vault mirror · nftables │
  └───────────────┬───────────────────────────────────────────────────────┘
                  │ loopback only: Ollama, broker, ask-bridge, Kiwix
  ┌───────────────▼───────────────────────────────────────────────────────┐
  │ SANDBOX (user aihv)  Paperclip → Hermes agents → helpers (search,     │
  │  wiki, prom, aihv-approve) · Podman sandbox without network           │
  └───────────────┬───────────────────────────────────────────────────────┘
                  │ allowlist: SERVER_IP_ADDRESS ports 80,443,3000,3002,8080,9090
  ┌───────────────▼───────────────────────────────────────────────────────┐
  │ HOMELAB SERVER_IP_ADDRESS (Docker)  Gitea · SearXNG · Prometheus · Grafana  │
  │  ntfy · Authelia · Nginx Proxy Manager · Pi-hole · Portainer · …      │
  └───────────────────────────────────────────────────────────────────────┘
```

A drawn version of this is in the appendix (Mermaid; Obsidian renders it).

---

## Cheat sheet: the commands and keys you use most

| I want to… | Do this |
| --- | --- |
| see if everything is healthy | `aihv-status` |
| see which model is loaded | `ollama ps` (CONTEXT must say 65536) |
| give the company work | Paperclip → New issue → assign to Amaterasu (several parts) or a specialist |
| talk to an agent in a terminal | `herdr`, then in a pane `aihv-agent <profile>` |
| follow what the agents are doing | `aihv-logs` (service log) and the run transcript in Paperclip |
| restart an `aihv` service | `aihvctl restart paperclipai` (or `aihv-ask`) |
| approve or deny an action | phone: ntfy topic `ai-approve` → Approve / Deny |
| **stop everything now** | phone **STOP AGENTS** · `Ctrl+PgDn` · voice: wake word, then "emergency stop" · terminal `STOP` |
| resume after a stop | `RESUME` (asks for your sudo password on purpose) |
| talk by voice | say the wake word (default "hey jarvis") or press `Ctrl+PgUp` (`aihv-voice-ctl talk`) |
| mute the wake word | `aihv-voice-ctl mute` |
| add a new agent | `aihv-new-agent` + the Paperclip form (section 6.4) |
| check the audit logs | `python3 /opt/aihv/lib/audit_logger.py verify` (and `… verify /var/log/aihv/broker.log`) |
| check what the firewall blocked | `sudo nft list counter inet aihv aihv_rejects` (cumulative; judge the daily increase) |

---

## 2. Daily 60-second check

Install the two helper commands once (`host$`):

```bash
mkdir -p ~/.local/bin
cat > ~/.local/bin/aihv-status << 'EOF'
#!/bin/bash
# aihv-status: one-screen health check of the AI homelab (run as host)
cd /tmp
AU=$(id -u aihv)
row() { printf '  %-26s %s\n' "$1" "$2"; }

echo "== GPU model server =="
ollama ps

echo; echo "== host user services =="
for u in aihv-broker aihv-exporter aihv-voice kiwix aihv-vault-sync.timer; do
  row "$u" "$(systemctl --user is-active "$u" 2>&1)"
done

echo; echo "== aihv user services (asks for your sudo password once) =="
for u in paperclipai aihv-ask aihv-audit.timer; do
  row "$u" "$(sudo -u aihv env XDG_RUNTIME_DIR=/run/user/$AU systemctl --user is-active "$u" 2>&1)"
done

echo; echo "== firewall and kill state =="
row "aihv-nft" "$(systemctl is-active aihv-nft)"
if [ -e /etc/aihv/STOPPED ]; then row "STOPPED lock" "PRESENT: agents are stopped, run RESUME"; else row "STOPPED lock" "absent"; fi
row "aihv processes" "$(pgrep -c -u aihv)"
echo "  egress attempts blocked so far:"
sudo nft list counter inet aihv aihv_rejects 2>/dev/null | sed 's/^/    /'

echo; echo "== audit logs (chain must verify) =="
python3 /opt/aihv/lib/audit_logger.py verify /var/log/aihv/audit.log
python3 /opt/aihv/lib/audit_logger.py verify /var/log/aihv/broker.log

echo; echo "== HTTP checks =="
for t in "Ollama|http://127.0.0.1:11434/api/tags" \
         "Paperclip|http://127.0.0.1:3100" \
         "Broker|http://127.0.0.1:8780/health" \
         "Kiwix|http://127.0.0.1:8084" \
         "Exporter|http://127.0.0.1:9091/metrics" \
         "Gitea|http://SERVER_IP_ADDRESS:3000" \
         "SearXNG|http://SERVER_IP_ADDRESS:8080" \
         "Prometheus|http://SERVER_IP_ADDRESS:9090/-/ready" \
         "ntfy|http://SERVER_IP_ADDRESS:8090/v1/health"; do
  n=${t%%|*}; u=${t#*|}
  c=$(curl -s -o /dev/null -m 4 -w '%{http_code}' "$u")
  row "$n" "HTTP $c"
done
EOF
cat > ~/.local/bin/aihvctl << 'EOF'
#!/bin/bash
# aihvctl <systemctl args>   e.g.  aihvctl restart aihv-ask   |   aihvctl status paperclipai
cd /tmp
exec sudo -u aihv env XDG_RUNTIME_DIR=/run/user/$(id -u aihv) systemctl --user "$@"
EOF
chmod +x ~/.local/bin/aihv-status ~/.local/bin/aihvctl
```

Then:

```bash
aihv-status                    # health of everything (asks for the sudo password once)
aihvctl restart aihv-ask       # control aihv's user services: restart / status / stop / start <unit>
```

Read the output like this:

| Line | Healthy | If not |
| --- | --- | --- |
| `ollama ps` | empty (idle) or one model with CONTEXT 65536 | no 65536 → wrong model name in an agent (guide 14.2) |
| host / aihv services | all `active` | `aihvctl status <unit>` or `journalctl --user -u <unit> -n 30` |
| `STOPPED lock` | absent | present → agents are stopped on purpose, run `RESUME` |
| egress attempts | counter 0 or unchanged | rising → something under `aihv` tried to leave; read the Prometheus alert and the audit log |
| audit logs | `OK: ok` twice | `FAIL` → treat as incident, do not resume agents until understood |
| HTTP checks | 200 (301/302/401 are fine for some) | `000` = unreachable: service down or port/firewall |

---

## 3. URLs and ports

**Desktop (Fedora, HOST_IP_ADDRESS), reachable on the desktop itself only unless noted:**

| What | URL / port | Notes |
| --- | --- | --- |
| Paperclip (agent company, issues, routines, approvals) | http://127.0.0.1:3100 | runs as `aihv`; localhost only |
| Ollama API (models) | http://127.0.0.1:11434 | `ollama ps`, `ollama list` |
| Broker (approvals, STOP, ntfy) | 127.0.0.1:8780 | token required, used by helpers |
| Voice bridge `aihv-ask` | 127.0.0.1:8765 | voice client → hypervisor |
| Kiwix (offline Wikipedia) | http://127.0.0.1:8084 | ZIM `wikipedia_en_all_nopic_2026-06` |
| Host exporter (metrics) | http://HOST_IP_ADDRESS:9091/metrics | scraped by Prometheus |
| Herdr | run `herdr` in a terminal | sessions persist, `ctrl+b q` detaches |

**Homelab (Debian, SERVER_IP_ADDRESS):**

| What | URL | Notes |
| --- | --- | --- |
| Gitea (git, pull requests) | http://SERVER_IP_ADDRESS:3000 | bot user `aihv-bot`, protected `main` |
| SearXNG (search) | http://SERVER_IP_ADDRESS:8080 | JSON API enabled for the agents |
| Prometheus | http://SERVER_IP_ADDRESS:9090 | targets: `aihv` (host:9091) |
| ntfy (notifications) | http://SERVER_IP_ADDRESS:8090 | topics `ai-alerts`, `ai-approve`, `ai-control` |
| Pi-hole admin | http://SERVER_IP_ADDRESS:8083/admin | DNS |
| Grafana, Portainer, Nginx Proxy Manager, Authelia, FileBrowser | fill in your ports/names | list them with the command below |

```bash
# [server]  list every container with its published ports, then fill the table above
docker ps --format 'table {{.Names}}\t{{.Ports}}'
```

**Docs:** docs.paperclip.ing · hermes-agent.nousresearch.com/docs · herdr.dev · docs.ntfy.sh · wiki.kiwix.org

---

## 4. Who runs what

| Component | User | How to control it | Log |
| --- | --- | --- | --- |
| Ollama | root (system) | `sudo systemctl restart ollama` | `journalctl -u ollama` |
| Firewall for `aihv` | root | `sudo systemctl restart aihv-nft` | `sudo nft list table inet aihv` |
| Broker (approvals, STOP) | host | `systemctl --user restart aihv-broker` | `journalctl --user -u aihv-broker` |
| Exporter | host | `systemctl --user restart aihv-exporter` | `journalctl --user -u aihv-exporter` |
| Voice client | host | `systemctl --user restart aihv-voice` | `journalctl --user -u aihv-voice -f` |
| Kiwix (Quadlet container) | host | `systemctl --user restart kiwix` | `journalctl --user -u kiwix` |
| Vault mirror | host | `systemctl --user start aihv-vault-sync.service` (timer every 15 min) | `journalctl --user -u aihv-vault-sync` |
| Paperclip | aihv | `aihvctl restart paperclipai` | `aihv-logs` (all aihv services) |
| Voice bridge | aihv | `aihvctl restart aihv-ask` | `aihv-logs` |
| Nightly audit graph (optional, Task 15) | aihv | `aihvctl status aihv-audit.timer` | `aihv-logs` |
| Hermes agents (interactive) | aihv | `aihv-agent <profile>` | the pane itself |

`aihv-agent` and `aihv-logs` come from guide Task 8 (Herdr on host).

---

## 5. The agents

| Name | Role | Profile id | Model | Touches |
| --- | --- | --- | --- | --- |
| Amaterasu | CEO / Chief of Staff | `hypervisor` | `qwen3-30b-64k` | delegates only |
| Izanagi | CTO / Tech Lead | `coding` | `qwen3-coder-30b-64k` | `projects/`, Podman sandbox, Gitea PRs |
| Ame-no-Uzume | CISO | `security` | `qwen3-30b-64k` | `prom`, audit log, homelab status via approval |
| Sugawara | Head of Research | `research` | `qwen3-30b-64k` | `search` (SearXNG), `research/` |
| Izanami | Knowledge Manager | `librarian` | `qwen3-30b-64k` | read-only vault mirror, `wiki` (Kiwix) |
| Susanoo | IT infrastructure (later) | `network` | GLM test | not active |

Agent files live in `/home/aihv/.hermes/profiles/<profile>/` (`SOUL.md` = identity and rules, `config.yaml` = model). Working folders are in `/home/aihv/aihv-workspace/` (`projects`, `research`, `scratch`, `graphs`, `vault` → read-only mirror).

**How agents talk to Paperclip.** Each agent has one small command, `pc`, instead of Paperclip's skills (which a local model cannot handle): `pc whoami`, `pc agents`, `pc checkout`, `pc subtask`, `pc children`, `pc wait`, `pc finish`, `pc comment`, `pc status`. It lives root-owned in `/opt/aihv/bin` (`/usr/local/bin/pc` is a link), so agents cannot change it. The rules for using it are in every agent's `SOUL.md`.

**How a delegated request flows** (all of it was observed in the delegation test):

```
You create an issue for Amaterasu
  → she runs pc agents, then pc subtask for each specialist (one per specialist; duplicates are refused)
  → pc wait: the parent is "blocked by" the subtasks
  → the specialists run one after another, comment and set their subtask to done
  → Paperclip wakes Amaterasu once → pc finish: summary comment, parent = done
```

**Models:** only one 30B model is in memory at a time. Amaterasu, Sugawara, Izanami and Ame-no-Uzume share the instruct model (no reload between them); Izanagi uses the coder model, so switching to or from him costs a reload (up to a minute or two). Every model name carries `-64k` because Hermes needs a 64k context; a raw tag like `qwen3-coder:30b` runs with the wrong context.

---

## 6. Everyday work

### 6.1 Give the company work (Paperclip, http://127.0.0.1:3100)

* **New issue** → assign to **Amaterasu** for anything with several parts; she splits it into subtasks for the right agents. For one job assign the specialist directly.
* **Code changes:** create the issue for Izanagi **yourself** with **Reviewer = Ame-no-Uzume** and **Approver = Me**. When he finishes it goes to security review, then to you; you approve with a comment. (Subtasks that Amaterasu creates carry no review stages.)
* **Reviewer / Approver only where an agent changes something.** Read-only work (research, vault, audits) needs none.
* **Routines** (sidebar): *nightly security audit* 07:00 (Ame-no-Uzume), optional *weekly vault digest* (Izanami, Sunday 18:00). **Run** = run now. The audit's first line is a severity (CRITICAL / HIGH / MEDIUM / LOW / PASS); only a broken audit chain, a down core service or a critical alert is CRITICAL. A few rejected egress packets are normal.
* **Approvals / Inbox:** hire requests and issues waiting for your review. With *Settings → Company → Hiring → Require board approval for new hires* **on**, Amaterasu can only **request** a hire; nothing is created active until you approve (Reject terminates the draft). Leave it on.
* **Agents are idle by design.** Heartbeat timers are off; agents wake on assignment, comment, routine or *Wake now*. Don't pause agents to keep them quiet (a paused agent ignores assignments too); pause only for a real problem.
* **If something fails:** open the run (Agents → agent → Runs), read the red failure box, look the message up in section 10. **Do not press Retry** on a run that failed for a configuration reason.
* Paperclip listens on localhost only: use it at the desktop.

### 6.2 Talk to an agent directly (Herdr, `host$`)

```bash
herdr                           # start or reattach (ctrl+b then q detaches, agents keep running)
aihv-agent research             # inside a pane: interactive Hermes session of that profile, as aihv
aihv-logs                       # follow aihv's service logs (Paperclip runs)
```

Layout from guide Task 8: workspace `aihv` → tab `agents` (one pane per agent) and tab `ops` (logs, `watch -n 2 ollama ps`, GPU monitor). Herdr panes are interactive sessions; agents Paperclip runs in the background appear in Paperclip and in `aihv-logs`, not in panes. Keys: `ctrl+b`, release, then `c` new tab, `v` / `-` split, `q` detach; `herdr --default-config` prints all keys of your version.

### 6.3 Phone (ntfy app → server `http://SERVER_IP_ADDRESS:8090`, user `phone`)

| Topic | What you see | What you do |
| --- | --- | --- |
| `ai-approve` | request with **Approve** and **Deny** (tool, target, risk) | decide; unanswered requests expire after 5 minutes (max 15) |
| `ai-alerts` | broker messages, alerts, the pinned **aihv ACTIVE** card with the **STOP AGENTS** button | read; STOP only in an emergency |
| `ai-control` | the channel the buttons write to | nothing |

Away from home the phone needs your VPN (or a reverse proxy with auth) to reach the server.

---

### 6.4 Add or remove an agent (Hermes profile + Paperclip agent)

Add one only if it has a distinct job, tool set or permission level. Reuse the 30B instruct model unless you have a reason: a different model costs a reload on the single GPU.

```bash
# host$   the Hermes half: profile, model, 64k context, compression, tools off, SOUL.md with the pc rules
aihv-new-agent reviewer "Tsukuyomi" "Code Reviewer" qwen3-30b-64k \
  "You review diffs and pull requests read-only and report concrete findings. You never change code."
```

Then the Paperclip half (Agents → New agent; as board you approve a hire yourself) with the values the script prints:

| Field | Value |
| --- | --- |
| Name / Title / Reports to | display name, company title, Amaterasu (or another manager) |
| Adapter | Hermes (`hermes_local`) |
| Environment variable | `HERMES_HOME=/home/aihv/.hermes/profiles/<id>` |
| Model field | the exact Ollama name (never the default: it sends `auto` and fails) |
| Toolsets | `terminal,file` |
| Heartbeat on interval / Wake on demand | **off** / on |
| Max concurrent runs · Cooldown · `maxTurnsPerRun` · `timeoutSec` · `persistSession` | 1 · 30 · 40 · 1800 · off |
| Skills | only the core Paperclip skill |

Test with an issue: *"Run `pc whoami` and `pc agents` and post the output as a comment."* Then use `aihv-agent <id>` for an interactive pane, tell Amaterasu about it (edit the delegation line in `hypervisor/SOUL.md`), and add Reviewer/Approver rules or a routine if it needs them. Full procedure: guide Appendix A.

**Remove an agent:** terminate it in Paperclip, then `sudo -u aihv mv /home/aihv/.hermes/profiles/<id> /home/aihv/attic/` (run from `/tmp`).

## 7. Voice

**Pipeline:** microphone → wake word (openWakeWord) or hotkey → beep → Whisper (CPU) → `aihv-ask` bridge → Amaterasu → Kokoro (CPU) → speakers. It runs as `host` in `~/aihv-voice` (service `aihv-voice`, starts with your desktop session) and sends **text only** to the agents.

| Action | How |
| --- | --- |
| Talk by wake word | say the wake word (default **"hey jarvis"**, set `AIHV_WAKEWORD` in the unit to change), wait for the **beep**, speak, pause |
| Talk by hotkey | **`Ctrl+PgUp`** (runs `aihv-voice-ctl talk`) |
| **Emergency stop by hotkey** | **`Ctrl+PgDn`** (runs `sudo -n /usr/local/sbin/aihv-kill "hotkey STOP"`, works even if the voice client is down) |
| Emergency stop by voice | wake word or `Ctrl+PgUp`, then say **"emergency stop"**, "stop everything", "stop all agents" or "kill switch" |
| Mute / unmute wake word | `aihv-voice-ctl mute` (the hotkey keeps working) |
| End the client | `aihv-voice-ctl quit` (or `systemctl --user stop aihv-voice`) |

**Careful:** `aihv-voice-ctl stop` is also an **emergency stop**, not a "pause".

**Behaviour:** the client ignores the microphone while speaking (no echo loop). A reply that takes longer than 5 s triggers "One moment, the model is loading or busy". While one request is open, a second one is refused with "still working on your last request". After a STOP the bridge is gone, so voice answers "bridge not reachable" until you `RESUME`.

**First reply is slow?** The single GPU may be busy with a coding job or loading another model. Check `ollama ps`. A fast-lane model for small talk exists as **Improvement 13.6** in the guide; it is **not** installed.

| Problem | Try |
| --- | --- |
| wake word never reacts | `cd ~/aihv-voice && source venv/bin/activate`, `systemctl --user stop aihv-voice`, then `python voice_client.py --test-loop` (peak level should be ≥ 0.1) and `AIHV_WAKEWORD=all python voice_client.py --test-wake` |
| triggers by itself | raise `AIHV_WAKE_THRESHOLD` (0.5 → 0.7), or `aihv-voice-ctl mute` |
| no sound out / wrong microphone | `python voice_client.py --devices`, then `AIHV_MIC=<n>` / `AIHV_SPK=<n>` in the unit |
| quiet microphone | `AIHV_GAIN=3` in the unit, or raise the input volume |
| client not starting | `journalctl --user -u aihv-voice -n 40`; Whisper needs ~20–65 s to load |

Never run the client in a terminal while the service is running (both would open the microphone).

---

## 8. Safety: what stops what

| Level | Trigger | Effect | Undo |
| --- | --- | --- | --- |
| Soft | pause / terminate an agent in Paperclip | no new work for that agent | resume in Paperclip |
| **Hard** | phone **STOP AGENTS**, `Ctrl+PgDn`, voice STOP, terminal `STOP` | cuts the network for `aihv`, masks and stops its systemd user manager, terminates all its processes (incl. containers), writes `/etc/aihv/STOPPED` | **`RESUME`** (asks for your sudo password on purpose) |

```bash
STOP                      # alias for: sudo /usr/local/sbin/aihv-kill "terminal STOP"
sudo /usr/local/sbin/aihv-kill --dry-run   # prints what it would do, changes nothing
RESUME                    # alias for: sudo /usr/local/sbin/aihv-resume
```

After `RESUME`, check `aihv-status`, then `aihvctl status paperclipai` and the bridge.

**What the agents can and cannot reach:**

| Can | Cannot |
| --- | --- |
| loopback: Ollama, broker, bridge, Kiwix, their own services | the internet (IPv4 and IPv6), DNS, other LAN hosts |
| `SERVER_IP_ADDRESS` ports 80, 443, 3000, 3002, 8080, 9090 | ntfy (8090), SSH (22), Pi-hole admin (8083) |
| the vault only as a **read-only mirror** | your live vault, `/home/host`, the SSH key, tokens of the broker |
| homelab status only through **an approval you give on the phone** | any other homelab command |

Approvals go through the broker: the agent only asks (`aihv-approve`), it never sees the ntfy credentials or the one-time code on the buttons, so it cannot approve itself.

**Audit:** two append-only logs, `/var/log/aihv/audit.log` (agent side) and `/var/log/aihv/broker.log` (approvals, STOP). Check with `python3 /opt/aihv/lib/audit_logger.py verify [path]`. Monitoring alerts (Prometheus): exporter down, Ollama down, Paperclip down, audit chain broken, **egress attempt**, agents stopped, GPU hot, host memory low. (Delivery to the phone via Alertmanager is still open, Task 10.3.)

---

### Do and don't

| Do | Don't |
| --- | --- |
| keep heartbeats off and the model field explicit | give `aihv` sudo, or put anything it can edit into `/opt/aihv` or `/usr/local/sbin` |
| hand files to `aihv` through `/srv/aihv` | open ports to the internet or allow more ports than an agent needs |
| run `aihv-status` once a day and read the nightly audit | paste tokens into notes, issues, comments or chats |
| read the audit log before `RESUME` after an unexplained stop | press Retry on configuration failures, or pause agents just to quiet them |
| stop the voice service before running `voice_client.py` in a terminal | run the voice client twice (both open the microphone) |

## 9. Maintenance

**`aihv` has no internet, by design.** Install on `host`, then hand over:

| Need | How |
| --- | --- |
| Python packages for `aihv` | `host$` `pip download --only-binary=:all: -d /srv/aihv/wheels <pkg>` (use a venv with the same Python minor version), then `aihv$` `~/venv/bin/pip install --no-index --find-links /srv/aihv/wheels <pkg>`; delete the wheels folder |
| Container images | `host$` `podman pull …`, `podman save -o /tmp/x.tar …`, `install -m 640 -o host -g aihv /tmp/x.tar /srv/aihv/`; `aihv$` `podman load -i /srv/aihv/x.tar` |
| Herdr update | `host$` `herdr update`, then copy the binary to `/home/aihv/.local/bin/` (only needed if you run Herdr as aihv) |
| Something else, short window | `sudo systemctl stop aihv-nft`, do the install, `sudo systemctl start aihv-nft` immediately |
| Allow a new homelab port for agents | edit `/etc/nftables/aihv.nft` (root), `sudo nft -c -f /etc/nftables/aihv.nft`, `sudo systemctl restart aihv-nft` |

**Models:** `ollama list`, `ollama ps`; a model needs a `-64k` Modelfile (`PARAMETER num_ctx 65536`) and a base model whose trained context is at least 64k (`ollama show <model>`).

**Updates:** Ollama (installer), Hermes (re-run its installer as `aihv` inside a maintenance window, see the Hermes docs), Paperclip (`docs.paperclip.ing` → *Update Paperclip*), Docker images on the server via Portainer.

**Secrets:** never put them in notes or the guide. Rotate a token by creating the new one first (`ntfy token add`, Gitea token page, `openssl rand -hex 32` for the local tokens), updating the file in section 12, restarting the unit, then deleting the old one.

**Backups (recommended, not set up yet):** Paperclip data `/home/aihv/.paperclip`, agent profiles `/home/aihv/.hermes`, `/home/aihv/aihv-workspace`, `/etc/nftables/aihv.nft`, `/usr/local/sbin/aihv-*`, `/etc/sudoers.d/aihv-broker`, `/etc/sudoers.d/host-as-aihv`, `~/.config/aihv-broker/`, `/opt/aihv`, the ntfy database on the server, Gitea. Use restic/borg to the server or an external disk; `aihv`'s data needs `sudo` to read.

**Disk:** the 30B models are about 19 GB each; check `df -h` before pulling new ones.

---

## 10. Troubleshooting quick table

| Symptom | First look | Likely fix |
| --- | --- | --- |
| Agent answers with the wrong model/identity | `ollama ps`; agent env in Paperclip | `HERMES_HOME` missing, or a value in the model field (guide 14.2) |
| Task stuck or looping | Paperclip run transcript, `aihv-logs`, `ollama ps` | heartbeat off, concurrency 1, `maxTurnsPerRun`; look for a model swap taking minutes |
| `hermes: command not found` in a run | agent env | add `PATH=/home/aihv/venv/bin:…` |
| Voice says "bridge not reachable" | `aihvctl status aihv-ask`, `STOPPED` lock | `RESUME`, then restart `aihv-ask` |
| `Checking Node.js…` text in replies | `node --version` | `sudo dnf install -y nodejs` |
| ntfy phone shows nothing | broker log, token | tokens in `~/.config/aihv-broker/env`; `curl` with the real token; wait out a 429 |
| `aihv-approve` expires | broker log | ntfy publish failed (token/ACL); fix and retry |
| Git push rejected | expected on `main` | open a PR on a feature branch |
| `search` fails | `docker logs searxng` | `secret_key` and `formats: json` in `settings.yml` |
| `wiki` fails | `curl 127.0.0.1:8084` | `systemctl --user restart kiwix` |
| `cannot chdir to /home/host` | you ran `sudo -u aihv …` from your home | `cd /tmp` first |
| Something under `aihv` tried the internet | egress counter, Prometheus alert, audit log | read what ran; `STOP` if unsure |
| `HTTP 404: model 'auto' not found` | the agent's model field in Paperclip | set it to the exact name (`qwen3-30b-64k` / `qwen3-coder-30b-64k`) |
| `Cannot reconcile Hermes skill …` | a skill folder of the same name in the profile | move the folders aside (guide 8.3 script), wake the agent again |
| `[subagent-0] … 'codex'`, loops over skills / clarify / memory | Hermes tools that a 30B model misuses | disable the toolsets (guide 7.3), toolsets `terminal,file` |
| five subtasks instead of two, "repair" wake | waited without a blocker, no duplicate guard | `pc wait` and the `pc subtask` guard (guide 8.2), cancel the extra subtasks |
| parent stays In Progress after the subtasks are done | the agent did not run `pc finish` | check the SOUL rule, set the issue to done by hand |
| the agent prints a `pc …` command but nothing changes | it wrote the command instead of running it | SOUL rule "execute with your terminal tool"; end routine text with a RUN line |
| runs compact the context and never finish | resumed sessions, big prompt, API output | `persistSession` off, compression settings (guide 7.2), keep outputs short |
| audit says CRITICAL for the egress counter | cumulative total used instead of the increase | `prom query 'increase(aihv_egress_rejects_total[24h])'` |
| `pc: command not found` / `missing environment variables` | not on the PATH / not inside a Paperclip run | `/usr/local/bin/pc` link; run `pc` from an agent issue, not a terminal |
| anything else | guide **Appendix B** lists every error met during the build | |

---

## 11. Improvements (not done)

* **13.6 Voice fast lane** (small always-loaded model for simple questions).
* **Task 10.3** Alertmanager → ntfy so Prometheus alerts reach the phone.
* **Backups** (section 9) and a restore test.
* **Remote Paperclip access** over Tailscale or an SSH tunnel.
* **Reviewer agent** (read-only profile; create it with `aihv-new-agent`) and **Susanoo** (network, after the GLM test).
* **Separate Linux user for Paperclip.** The agents run as the same user as the Paperclip service and can read and write its data directory; a separate user or stricter permissions closes that gap.
* **Custom wake word** "Hey Amaterasu"; log rotation for the append-only logs.
* Put the tokens in **Vaultwarden** (host only), if it is running; it is in your diagram but not in the last `docker ps`.
* Strengthen the coding sandbox with a **VM** (your KVM Fedora VM) for risky code, later.

---

## 12. Where things live

| What | Path |
| --- | --- |
| Trusted code (root-owned, agents cannot edit) | `/opt/aihv/{lib,bin}` (`audit_logger.py`, `aihv-approve`, `pc`, `search`, `wiki`, `prom`, broker, exporter, sandbox); `/usr/local/bin/pc` is a link |
| Kill and resume scripts, lock | `/usr/local/sbin/aihv-kill`, `aihv-resume`, `/etc/aihv/STOPPED` |
| Firewall rules | `/etc/nftables/aihv.nft` (+ `aihv-nft.service`) |
| Sudo rules | `/etc/sudoers.d/aihv-broker`, `/etc/sudoers.d/host-as-aihv` |
| Audit logs | `/var/log/aihv/audit.log`, `/var/log/aihv/broker.log` |
| Broker config and ntfy tokens (host only) | `~/.config/aihv-broker/env` |
| Shared tokens for the bridges | `/srv/aihv/broker.token`, `/srv/aihv/ask.token` |
| Homelab SSH key (broker only) | `~/.ssh/aihv_homelab_ro` (server side: forced command `homelab-read-status.sh`) |
| Gitea bot token | `/home/aihv/.config/gitea-token` |
| Obsidian mirror | `/srv/aihv/vault` (source path in `~/.config/aihv/vault.env`) |
| Voice | `~/aihv-voice/` (client, Kokoro files, `whisper-medium/`) |
| Agents | `/home/aihv/.hermes/profiles/*` (`SOUL.md`, `config.yaml`), workspace `/home/aihv/aihv-workspace` |
| Your operator commands | `~/.local/bin/{aihv-status, aihvctl, aihv-agent, aihv-logs, aihv-voice-ctl, aihv-new-agent}` |
| Paperclip | `/home/aihv/.paperclip/` (service `paperclipai`) |
| Wikipedia ZIM | `~/Research/Wikipedia/wikipedia_en_all_nopic_2026-06.zim` |

---

## Appendix: diagram (Mermaid)

```mermaid
flowchart TB
  Phone["Phone: ntfy app (LAN or VPN)"]

  subgraph SRV["Debian homelab SERVER_IP_ADDRESS (Docker)"]
    NTFY["ntfy :8090"]
    PROM["Prometheus :9090"]
    GIT["Gitea :3000"]
    SX["SearXNG :8080"]
    OTH["Authelia, Nginx Proxy Manager, Pi-hole, Grafana, Portainer, FileBrowser"]
  end

  subgraph HOST["Fedora host HOST_IP_ADDRESS"]
    subgraph TR["Trusted: users host and root"]
      OLL["Ollama :11434 on RTX 3070"]
      BRK["aihv-broker :8780"]
      KILL["aihv-kill (root)"]
      VOICE["Voice client: wake word, Whisper, Kokoro"]
      EXP["aihv exporter :9091"]
      KIW["Kiwix :8084"]
      VAULT["Obsidian vault and read-only mirror"]
      FW["nftables table aihv"]
      HERDR["Herdr console"]
    end
    subgraph SB["Sandbox: user aihv"]
      PC["Paperclip :3100 (orchestrator)"]
      AG["Hermes agents: Amaterasu, Izanagi, Ame-no-Uzume, Sugawara, Izanami"]
      ASK["aihv-ask :8765"]
      POD["Podman sandbox without network"]
    end
  end

  Phone <--> NTFY
  BRK <-->|"approvals and STOP"| NTFY
  BRK -->|"runs"| KILL
  VOICE -->|"text"| ASK
  VOICE -->|"voice STOP"| KILL
  ASK --> AG
  PC --> AG
  AG -->|"models"| OLL
  AG -->|"ask approval"| BRK
  AG -->|"read only"| VAULT
  AG --> KIW
  AG -->|"allowlist"| SX
  AG -->|"pull requests over HTTP"| GIT
  AG -->|"alerts"| PROM
  AG --> POD
  PROM -->|"scrape"| EXP
  BRK -->|"read-only status via SSH"| OTH
  HERDR -->|"sudo -u aihv"| AG
  FW -.->|"egress filter"| AG
```
