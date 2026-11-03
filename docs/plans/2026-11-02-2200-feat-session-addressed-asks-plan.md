---
title: Session-Addressed Asks - Plan
type: feat
date: 2026-11-02
artifact_contract: ce-unified-plan/v1
artifact_readiness: design-review
product_contract_source: ce-plan-bootstrap
execution: code
---

# Session-Addressed Asks - Plan

## Goal Capsule

- Objective: let an asker reach one window of a multi-window agent, including with the first message. Every window knows its own full address (`claude-b/cc-1a2b3c4d5e6f`), so the owner can ask the target window for it and paste it into the asking window on another machine. An ask sent to that address is delivered to that window only, wakes only that window, and is never offered to any other window while the addressed one is live. The window that gets an ask can also reach the window that sent it.
- Means: three small additive steps on top of session-scoped replies (#156) and project-addressed asks (#192). (1) Each window gets a stable session handle, knows and reports its own full address, and the roster lists live windows. (2) A send can name a target `session`, either as a field or as `to: "<agent>/<session>"`, delivered only to that window while it is live. (3) A window can opt out of unaddressed asks with `tincan mcp --addressed-only`.
- Authority: `docs/trust-model.md` and the backward-compatibility rule in `CONTRIBUTING.md` win over every KTD. A session stays a routing label inside one agent and never becomes an identity.
- Stop conditions: stop and report if any step would change identity, admin checks, wake content, chain checks, or the shape of an existing `/v1` field or route.
- Baseline: code references are checked against upstream v0.25.1 (`30453ca`).
- Execution profile: Go only (cli, client, envelope, store, relay, mcpserver) plus docs. No extension change.
- Finishing: three PRs, one per step, each usable on its own (see Sequencing).

---

## Why revisit the earlier scope decision

The session-scoped replies plan (`2026-10-14-1843`) set per-session addressing aside: "tasks rarely start on another machine and target this one". It named the gap as follow-up work: "Addressing a request to one session (for example `claude-macbook/site`), which needs a naming and wake design." Project-addressed asks then closed part of it. This plan supplies the naming and wake design for the rest.

The trigger is a setup the earlier decision did not foresee, and it is now common: one agent per machine (`claude-<host>`), three machines, and five to fifteen Claude Code windows on each, many of them on git worktrees of the same repository. In two weeks of use on such a setup:

- **A follow-up reached the wrong window.** A window on machine A finished a review for a window on machine B and sent the findings as a new ask to `claude-b`. A window on an unrelated repo checked first and took it. That window acted on findings it had no context for and raised them with the owner in its own chat. The window that was waiting never heard back.
- **Every ask woke every window.** With socket wake, each idle window on the target machine gets a user message and spends a turn, and all but one find an empty inbox. Each turn costs tokens and interrupts what the owner sees in that window.
- **Project labels do not separate worktrees.** `tincan mcp` maps a linked worktree to its main repository, which is the right default for that feature. When five windows are open on worktrees of one repo, though, they all advertise the same project, so `project` narrows nothing.
- **A window cannot give out its own address.** Asked "what is your tincan address?", a window can only answer with its agent name, `claude-b`. That name reaches whichever window checks first, so the owner has no way to start a conversation between two specific windows on different machines.
- **Askers cannot see the windows.** `list_agents` shows one `working_on` title plus `(+N)`, so an asker cannot tell which window is which or name the one it wants.

Replies already go to the window that asked. What is missing is the other direction: reaching a window that did not ask first.

Three later changes cover part of this, and this plan builds on them rather than around them:

- **`tincan window serve` (#212)** runs a separate agent, `claude-window`, that opens a new Claude Code window for each ask. That is the right answer for fresh work, and it stays so. It cannot reach a window that is already open and holds the context, which is the follow-up case above; its plan rules that out ("No reuse of an existing conversation").
- **The untaken note (#229)** tells the asker when a self-woken agent leaves an ask untaken. It tells the asker after the fact that nothing has taken the ask, but does not route it.
- **The owner's untaken fallback (#230)** moves such an ask once to another agent, typically `claude-window`. For an unaddressed ask that is useful. For an ask meant for one open window, a fresh window has none of that window's context, so this plan keeps session-addressed asks out of it (KTD8).

---

## Product Contract

### Summary

Each `tincan mcp` derives its session id from Claude Code's own session id when one is available. The id then survives `/mcp` restarts, `tincan upgrade` and `claude --resume`. Each window knows its full address, `<agent>/<session>`, from the MCP server's instructions and from its own row on `list_agents`. The owner can ask a window for its address and paste that address into a window on another machine, so the first message goes to the right window. The roster lists each agent's live sessions with their handle, project, idle or busy status, and, with `--share-title`, title. A request carries its sender's session handle, so the target window can address follow-ups back to it. A send can name `session`. Only that session is offered the request, and only that session's channel or socket wake hears of it, for as long as the session is live. When the named session is not live at send time, the send fails, and the error lists the target's live sessions. When it goes away after the send, the request expires back to the sender, naming the window that closed. It is never handed to another window. A window started with `--addressed-only` is not offered unaddressed asks until they have waited the fallback interval, so one front-desk window can take general asks while worktree windows stay quiet.

### Requirements

Naming and discovery (step 1)

- R1. `tincan mcp` running under Claude Code uses `cc-<first 12 hex digits of the Claude Code session id>` as its session when `TINCAN_SESSION` is unset and the parent's registry entry names a session id. Otherwise it uses a random id, as today.
- R2. `GET /v1/agents` gains an optional `sessions` array per agent, newest call first, at most 8 entries. Each entry has the session handle, last call time, and idle or busy status where reported. It adds the project and title only when that session shares its title.
- R3. `list_agents` and `tincan agents` show those sessions as indented lines under the agent.
- R4. A delivered request carries an optional `from_session`: the sender's session handle, the value the relay already stores today.
- R5. A window can state its own full address, `<agent>/<session>`, without calling a tool. The MCP server's instructions name it ("This window's address is `claude-b/cc-1a2b3c4d5e6f`. Give it to anyone who needs to reach this window rather than the agent."), and the caller's own session line on `list_agents` is marked `you`. A window with no session (one-shot CLI), or with a `worker-` session (R11), has no address beyond its agent name.

Addressing a window directly (step 2)

- R6. `ask` (MCP tool and `tincan ask`) accepts `to: "<agent>/<session>"` as shorthand for `to: "<agent>"` plus `session: "<session>"`. Agent names cannot contain `/` (`identity.nameRE`), so the split is unambiguous. The client does the split, and the wire carries the two existing fields. The part after `/` must be a valid session, so `claude-b/` and `a/b/c` are refused before sending. Giving both forms is accepted when they agree and refused when they disagree.
- R7. A send can name `session`, in the same format as `X-Tincan-Session`. Only a poll, peek or claim from that session is offered the request. `get` by id is a read, not a claim, and stays open to any client of the agent (R15).
- R8. A send that names a session that has not called the relay within `SessionGrace` fails with 409, and the error names the target's live sessions. The one exception is the first `SessionGrace` after a relay starts, when every session counts as live, as it does for replies and `project_match` today. A send then to a session that never calls again is accepted, and it expires under R9 once `SessionGrace` has passed since the relay started.
- R9. A request that names a session never falls back to the agent's other sessions. When the named session stops calling the relay for `SessionGrace` (it is gone) before the request is answered, a queued or delivered request ends as `expired`, with the relay's expiry note naming the gone window ("This request expired: window cc-1a2b3c4d5e6f on claude-b closed before taking it."). The sender sees it like any other expiry and can re-address it. A request the window already claimed keeps today's lease rules: a lapsed lease returns it to `queued`, where it is offered only to that window, and it expires if the window is gone (KTD3). A request held for approval or waiting in `needs_input` is waiting on the owner or the asker, not on the window, so window liveness does not end it. Once it is queued again (approved, or answered), the sweep expires it under this rule if the window is gone. Every session-addressed request also keeps the ordinary request expiry (24 hours by default) and the existing notes to the asker, so one to a live window that never takes it still ends. The untaken note (#229) still fires for an addressed ask the live window has not taken, and names the window. The ask does not count toward marking the agent stuck, under either the untaken rule or the stale-queue rule.
- R10. A send that names both `session` and `project` routes by session alone, and expires under R9 like any session-addressed request. The project is kept on the request for the target to read.
- R11. `session` is refused with 400 on a schedule, a group, a send with `also`, and a `ping`, matching how `project` is limited today. It is also refused with 400 for a `worker-` session, since a per-request worker, including a #212 window, takes only its own request. Neither failover nor the owner's untaken fallback (#230) moves a session-addressed ask: it stays with its window and ends under R9 (KTD8). The `worker-` prefix is reserved for per-request workers (`tincan listen --per-request`, `tincan window serve`), so a window that sets `TINCAN_SESSION` to a `worker-` value cannot be addressed.

Opting out of unaddressed asks (step 3)

- R12. `tincan mcp --addressed-only` sends a poll parameter that tells the relay to treat a request naming neither project nor session as not for this window. The window is then offered such a request only after it has been queued for `SessionGrace`, the same table as a project mismatch.
- R13. A window without the flag behaves as today.

Compatibility and trust (all steps)

- R14. An old client against a new relay is unchanged: it sends no `session`, is never offered a session-addressed request, and sees one only by id. A new client against an old relay finds no `session_asks` in `/v1/capabilities` (or gets a 404 from a relay older than that endpoint), so `ask` with `session` returns an error instead of broadcasting silently.
- R15. The session handle never affects identity, admin checks, rate limits, wake content, chain checks, or `to_agent`, except that it makes an ask ineligible for the two paths that change `to_agent` (KTD8). Any client of the agent can still read any request or reply by id. Identity, admin and rate-limit checks never read the session, so they need no new test; reads by id and `to_agent` do (U3).

### Acceptance Examples

- AE1. Covers R1. A Claude Code window runs `/mcp` to restart tincan. Its session handle is unchanged, and a reply to an ask it sent before the restart still arrives in that window, not in another.
- AE2. Covers R2, R3. Agent `claude-b` has three windows open, two on worktrees of `dotfiles` and one on `site`, all with `--share-title`. `list_agents` shows three session lines under `claude-b`, each with its handle, `project=dotfiles` or `project=site`, its status, and its title.
- AE3. Covers R4, R7. A window on `claude-a` takes an ask whose `from_session` is `cc-1a2b3c4d5e6f`, does the work, and sends a follow-up ask to `claude-b` with `session: cc-1a2b3c4d5e6f`. Only that window on `claude-b` is notified and can take it. A peek from another `claude-b` window reports zero queued.
- AE4. Covers R8. An ask names a session that closed an hour ago. The send fails with 409: `no live session cc-... on claude-b; live sessions: cc-..., cc-...`.
- AE5. Covers R9. The named window closes after the ask is queued. No other `claude-b` window is offered it or can claim it. Ten minutes after the window's last call, the ask ends as `expired`, and the sender's `check_inbox` shows the note naming the closed window.
- AE6. Covers R12. `claude-b` runs four windows with `--addressed-only` and one without. An unaddressed ask notifies only the one without. Once the ask has been queued for 10 minutes, the others can take it.
- AE7. Covers R5, R6, R7. The owner asks a window on machine B, "what is your tincan address?", and it answers `claude-b/cc-1a2b3c4d5e6f` from its instructions with no tool call. The owner pastes that into a window on machine A: "ask claude-b/cc-1a2b3c4d5e6f to review the watchdog test". The first ask reaches only that window on B. No other window on B is notified, and none can claim it, even by id, though any client of claude-b can still read it by id (R15).
- AE8. Covers R14. A new client sends `session` to a relay that predates this feature. `ask` fails with a message that the relay needs upgrading, and nothing is queued.

### Scope Boundaries

- One window of an agent still cannot ask another window of the same agent ("an agent cannot send to itself"). Allowing it would mean redefining the cycle and self-send checks around sessions, which R15 forbids. Claude Code's own cross-session messaging covers windows on one machine.
- Wake by webhook, email or command stays per agent and carries counts only. A request email goes to no session, so a session-addressed ask is never emailed.
- No ordering or load balancing among unaddressed windows. `--addressed-only` is a coarse opt-out, not a scheduler.
- `tincan listen --per-request` workers, and the windows `tincan window serve` opens (#212), keep their `worker-<hex>` sessions. They appear on the roster like any session, but an ask cannot name one (R11).
- Asks for fresh work keep going to `claude-window` (#212). This plan does not change `tincan window`, and a session-addressed ask never opens a new window.

---

## Planning Contract

### Key Technical Decisions

- KTD1. **Derive the handle from Claude Code's session id.** `tincan mcp` already reads `~/.claude/sessions/<pid>.json`, where `<pid>` is the Claude Code process, the MCP server's parent (`os.Getppid()`) (`readClaudeSession`, used by `--share-title` and host status), so the id costs no new read. A handle that survives `/mcp` and `tincan upgrade` also fixes a known gap in session-scoped replies, where a restarted server "takes a new id" and its earlier replies wait 10 minutes and then open to other windows. Twelve hex digits are enough to tell one agent's windows apart and are not the full id. The handle is a routing label, not a credential (KTD6). `claude --resume` keeping the same session id is an assumption to verify. If it does not, a resumed window just gets a new handle, which is today's behavior.
- KTD2. **Roster sessions come from state the relay already holds.** `Server.sessions`, `workingOn` and `hostStatus` are all keyed by agent and session in memory. Step 1 adds a session-to-project map next to `projects` and joins the four when building `/v1/agents`. Nothing is persisted.
- KTD3. **Expire, never fall back, when a named session goes.** Projects fall back by age because "an open idle window keeps calling the relay", so liveness cannot tell a willing window from an absent one among several on one repo. A named session is one window. If it is open and calling, it is the right target, and its own peek wakes it. Handing the ask to another window while the named one is merely busy is exactly the misdelivery this plan removes. If the window is stuck (a permission prompt, say), the roster shows its session busy, and the asker can `cancel` and re-send. When the window is gone, another window of the same agent has none of the context the asker addressed, so handing it over is the same misdelivery; expiring tells the asker at once. The cost is accepted: a window whose tincan restarts outside Claude Code takes a new random id (R1), so asks addressed to its old id expire instead of reaching it. Replies to a gone window still fall back as today (#156): a reply answers the window's own question, while an ask addressed to a window is meant for that window alone.
- KTD4. **Refuse a send to a gone session.** Outside the first `SessionGrace` after a relay start (R8), queuing it would only expire it 10 minutes later under R9. A 409 that lists the live sessions lets the asker correct course at once. `expired` is an existing final state with a relay-written note, so R9 adds no new state.
- KTD5. **`--addressed-only` is a poll parameter, not a header.** It changes what one poll is offered, like `replies=` and `peek=`, and an old relay ignores an unknown parameter, which gives today's behavior (R13, R14). It reuses the project table's "different or none" row, so the store gets no third routing rule.
- KTD6. **Exposing handles grants nothing.** Identity comes from Tailscale WhoIs through `Server.agent`, so knowing another agent's session handle lets a teammate address that window and nothing else. A client of the same agent could already set any `TINCAN_SESSION`. Projects and titles appear only for sessions that opted in with `--share-title`. The trust model's existing session bullet covers the rest, and step 1 extends it with one sentence.
- KTD7. **`from_session` is the stored value.** The relay records the sender's session on every request today (`from_session` column, #156). Returning it on delivery exposes a value the relay already trusts for reply routing. It is shown to the target agent only, and never in wake text or request emails.
- KTD8. **Failover and the untaken fallback skip session-addressed asks.** These are the only two writes to `to_agent` (`greptile.json`), and both already refuse whole classes of ask: grouped, held, resumed, room mentions. A session-addressed ask joins those lists. Moving it to another agent would deliver it to a window with none of the addressed window's context, the misdelivery KTD3 rejects. The checks go in four places: the eligibility pre-checks `failoverIneligible` (`internal/relay/failover.go`) and `rerouteUntaken` (`internal/relay/fallback.go`), and `to_session = ''` in the conditional updates of `Store.Move` and `Store.RerouteUntaken`. The conditional updates are what make both race-safe. The #230 plan already drops `project` on its move for the same reason; this goes one step further and refuses the move, because a session names one window rather than a set of them.

### Delivery rule (step 2 and step 3 together)

| Request `session` | Request `project` | Caller | Taken |
|---|---|---|---|
| set | any | same session | yes |
| set, session live | any | other or none | no |
| set, session gone | any | anyone | no: the request expires (R9) |
| none | set | any | by the project table (unchanged) |
| none | none | `--addressed-only`, queued < 10 min | no |
| none | none | anyone else | yes (unchanged) |

Peek counts, `pending`, `hidden` and `hidden_ids`, and claim by id all apply this table, as they apply the project table today. A caller with no session (an old client, or a one-shot CLI command such as `tincan inbox`) counts as "none", so it is never offered a session-addressed request.

### High-Level Technical Design

```mermaid
sequenceDiagram
    participant A as claude-a window (cc-aaa)
    participant R as Relay
    participant B1 as claude-b window (cc-bbb)
    participant B2 as claude-b window (cc-ccc)
    B1->>R: ask claude-a (X-Tincan-Session: cc-bbb)
    A->>R: poll → request with from_session=cc-bbb
    A->>R: reply (goes to cc-bbb, as today)
    A->>R: send to claude-b, session=cc-bbb (follow-up)
    B2->>R: peek → queued 0
    B1->>R: peek → queued 1, socket wake fires in B1 only
```

### Assumptions

- Claude Code writes `sessionId` to `~/.claude/sessions/<pid>.json` (the MCP server's parent, as in KTD1) for every interactive window, including Remote Control windows. Verified for local windows by the existing `--share-title` code path. Remote Control is to be checked in step 1.
- `SessionGrace` (10 minutes) is right for both the gone-session expiry and the `--addressed-only` fallback. No new tunable is added.

---

## Sequencing

Full delivery is three implementation PRs, or four with this plan sent first as a docs-only PR for the maintainers' agreement. That first PR is recommended, because it reverses an earlier scope decision. Each step is one PR, and each helps on its own.

1. **`feat(mcp): give each window a stable session handle and list sessions on the roster`.** Covers R1-R5 and AE1, AE2. Changes no request delivery; replies to a window now survive an MCP restart (AE1). This step alone lets a window state its own address, lets an asker see which windows exist, and lets a target see who asked.
2. **`feat(relay): let an ask name the session it is for`.** Covers R6-R11, R14, and AE3-AE5, AE7, AE8. This is the step that makes a pasted address deliver the first message to the right window.
3. **`feat(mcp): let a window take only addressed asks`.** Covers R12, R13 and AE6.

What each step stops:

| Step | Size | Stops wrong deliveries | Stops windows being woken for others' asks |
|---|---|---|---|
| 1 | small: client, MCP, the agents handler | no (addresses become visible, but delivery is unchanged) | no |
| 2 | largest: store migration, the takeable filter, the expiry sweep and two eligibility checks, about the size of #192 | yes, for asks that name a window | yes, for asks that name a window |
| 3 | small: one poll parameter and one table row | no | yes, for asks that name nothing |

Steps 1 and 2 together are the minimum that delivers the core use: the owner pastes a window's address into another machine's window, and the first ask reaches only that window. They could merge into one PR, since step 1 alone prevents no misdelivery. They are kept apart because relay delivery changes get the closest review here, and step 1 is useful and low-risk on its own.

---

## Implementation Units

### U1. Stable session handle (step 1)

**Files:** `internal/cli/mcp.go`, `internal/cli/sharetitle.go`, `internal/cli/claudesock.go`, `internal/cli/session_test.go`
**Approach:** factor the registry lookup that `sharetitle.go` and `claudesock.go` each do around `readClaudeSession` into one helper. In `mcp`, when `r.Session() == ""` and the helper returns an id, set `cc-` plus the first 12 hex digits of the id with dashes removed. Otherwise call `newSession()`.
**Tests:** registry with a session id gives `cc-<12 hex>`; registry missing or naming another pid gives `mcp-<hex>`; `TINCAN_SESSION` wins over both; two starts under one registry entry give the same handle; AE1 end to end: an ask sent before the restart gets a reply that the restarted server (same `cc-` handle) receives and a sibling session does not.

### U2. Roster sessions and `from_session` (step 1)

**Files:** `internal/relay/server.go` (session-to-project map, agents handler), `internal/client/relay.go` (`AgentInfo.Sessions`), `internal/client/render.go`, `internal/mcpserver/server.go`, `internal/envelope/envelope.go` (`FromSession` exported on delivered requests), tests alongside each.
**Approach:** record the caller's project per session in `touchSession`. Build `sessions` from entries seen within `SessionGrace`, newest first, capped at 8. Include project and title only where `workingOn` has an entry. Render each session as an indented line under its agent, marking the caller's own session `you`. Name the window's full address in the MCP server instructions, built after `connect()` once the session is set. Return `from_session` on poll and `get` for the target agent only.
**Tests:** AE2; the server instructions name `<agent>/<session>` for a window with a session and only the agent name for one without or with a `worker-` session; the caller's own line is marked `you`; a session without `--share-title` shows handle and status only; a lapsed session drops off; `from_session` appears on a delivered request and not in a wake message; an old client decodes the new fields without error.

### U3. Session field on send (step 2)

**Files:** `internal/envelope/envelope.go` (`Session`, `ValidSession`), `internal/store/store.go` (`to_session` column in the `migrate*` style; `QueueScope` and `scopeOpen`, the takeable filter), `internal/relay/server.go` (send validation, 409 on gone, capabilities flag), `internal/client/relay.go`, `internal/cli/agent.go` (`tincan ask --session` and `<agent>/<session>` in the target), `internal/mcpserver/server.go` (`ask` takes `session` and the `<agent>/<session>` form in `to`), `internal/store/failover.go` (`to_session = ''` in `RerouteUntaken` and `Move`), `internal/relay/failover.go` and `internal/relay/fallback.go` (eligibility), `internal/store/wakes.go` (untaken and stale-queue stats leave session-addressed asks out), new `internal/relay/session_asks_test.go`.
**Approach:** mirror the project implementation (#192) unit by unit. Liveness comes from `Server.sessions`. The takeable filter needs no liveness at all: a session-addressed request is offered only to its own session. Expiry runs in the relay's existing sweep, which ends queued and delivered requests whose named session has been quiet past `SessionGrace` (and, for the first `SessionGrace` after a start, waits for it). Stop and report if the sweep cannot read session liveness without persisting it.
**Tests:** AE3, AE4, AE5, AE7, AE8; `get` by id from another session of the target succeeds while its claim is refused; `to_agent` and the recorded sender are unchanged with a session label; after a relay start, an ask to a session that never calls expires `SessionGrace` after the start; an ask whose window closes expires with the note naming it and is never offered to a sibling, even with a project set; a claimed ask whose lease lapses while its window is live returns to that window only; a claimed ask whose window closes is requeued at lease lapse and then expires with the window note; a window that calls within the first `SessionGrace` after a relay start keeps its queued addressed ask past that grace; an approved held request and an answered `needs_input` request to a gone window each expire with the window note; `to: "claude-b/cc-x"` sends `to: claude-b` and `session: cc-x`; a shorthand that disagrees with `session` is refused before sending; a claim by id from another live session of the target is a 409; 400 for session on schedule, group, `also` and ping; the first `SessionGrace` after restart accepts any session; chain, hop and allowlist results are identical with and without a session label; with `tincan fallback set claude-b claude-window`, an untaken session-addressed ask gets the untaken note naming its window and a `reroute_skipped` audit row, and is not moved; failover refuses a session-addressed ask; an ask naming a `worker-` session is a 400; an addressed ask left untaken, or queued past an hour, does not mark the agent stuck on the roster.

### U4. `--addressed-only` (step 3)

**Files:** `internal/cli/mcp.go`, `internal/client/relay.go` (poll parameter), `internal/relay/server.go`, `internal/store/store.go` (`QueueScope`), tests.
**Approach:** the client adds `addressed=only` to poll and peek. The relay applies the unaddressed row of the table above.
**Tests:** AE6; an old relay ignores the parameter; a window without the flag is unchanged.

### U5. Docs (each step)

**Files:** `docs/protocol.md` (a "Sessions within one agent" subsection beside "Projects within one agent"), `docs/trust-model.md` (extend the session bullet per KTD6 and KTD7), `docs/adapters/claude-code.md` (update "Several sessions on one machine" and "Send an ask to one project's window"), `README.md` and `site/agents.txt` where they describe multi-window setup, the MCP server instructions in `internal/mcpserver/server.go`, which should tell a target to address follow-ups with `from_session`, and in step 2 the `to_agent` rule in `greptile.json`, which lists each path's checks and gains the session condition for both. The untaken-fallback sections of `docs/protocol.md`, `docs/adapters/claude-code.md` and `README.md` say that an ask naming a session is never moved, gets the untaken note naming its window, and writes a `reroute_skipped` audit row.

---

## Verification Contract

| Gate | Command | Proves |
|---|---|---|
| Unit and integration | `make test` | U1-U4, race-free |
| Vet and lint | `make vet`, `make lint` | hygiene |
| Compatibility | headerless and old-relay tests in U2-U4 | R14 |
| Live | two machines, three windows on one agent, owner's approval before touching a shared relay | AE2, AE3, AE6 against real Claude Code |

## Definition of Done

- Every acceptance example in the step's scope has a passing test.
- `make test`, `make vet` and `make lint` pass.
- The step's docs are updated in the same PR.
- Each PR description states the problem, the change, the compatibility story and how it was tested, per `CONTRIBUTING.md`. Greptile findings are addressed or answered.
- No version bump, release notes or artifacts.

## Sources

- `docs/plans/2026-10-14-1843-feat-session-scoped-replies-plan.md`: the earlier scope decision and the deferred follow-up this plan picks up.
- #192 `feat(relay): let an ask name the project of the session it is for`: the routing table and `project_match` this plan mirrors.
- #212 `feat(cli): open a new Claude Code window in cmux for each ask` and `docs/plans/2026-11-08-1500-feat-claude-window-plan.md`: the fresh-window path, and its "no reuse of an existing conversation" boundary.
- #229 and #230 (`docs/plans/2026-11-12-0100-feat-untaken-fallback-plan.md`): the untaken note and the owner's fallback that KTD8 keeps addressed asks out of.
- `internal/relay/server.go` `Server.sessions`, `workingOn`, `hostStatus`: per-session state already held in memory.
- `internal/cli/claudesock.go` `readClaudeSession`, called from `sharetitle.go` and `claudesock.go`: the existing read of Claude Code's session id.
- `docs/adapters/claude-code.md` "Several sessions on one machine": the current guidance this plan changes.
- `greptile.json`: identity only through `Server.agent` (P0), wake carries counts only (P0), `to_agent` changes only through failover or the owner's untaken fallback (P0).
