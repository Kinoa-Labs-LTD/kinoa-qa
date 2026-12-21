# KING-24279 — fold the verified planning findings into mcp-plan (short design)

## Intent

KING-24279 collects observations three planning chats made about the `mcp-plan` references.
Each was checked against kinoa-mcp `origin/develop` at `142551c0` (2026-12-15). Fix the ones
the code confirms, so the next plan is not written against an error code, tools or a dry-run
shape the stand no longer has.

## In scope

1. `GAME_ACCESS_DENIED` → `PROJECT_ACCESS_DENIED` (`ToolErrorCode` holds only the latter):
   `rules.md`.
2. Project argument names: the server takes `game_id` (≈54 tools: push, in-app, feature config,
   feature setting, P2P event, user list) **and** `project_id` (the rest), and `target_game_id`
   (24) and `target_project_id` (33). Check 24 of `check-layout.sh` and `plan-template.md` read
   all four; the error the check prints names the key it found.
3. `fixed-data.md`: `kinoa_games_list` → `kinoa_projects_list`; `kinoa_player_search` dropped
   (neither is in the server).
4. `stand-facts.md`, dry-run: the server omits `meta.confirmToken` (`ToolPreview.Meta` is
   `@JsonInclude(NON_NULL)`), not `null`.
5. `stand-facts.md`, admin role API: `roles.yml` also defines `developer` (`kinoa_*`, every tool
   but `admin_panel`).
6. `check-distribution.sh`: the uuid-position pattern also covers `project_id` /
   `target_project_id` / `projectId` (a real project uuid after `project_id` would ship today).
7. `plan-template.md`: a field whose pattern refuses `-` gets no `len<N>-` probe; §1 names the
   field's length as not reachable (a value the pattern refuses tests the pattern, not the length).
8. `rules.md`: the mint row of a role-revocation pair is the second exception to "grey-box probes
   last": a preview only, in the checkpoint before the one that revokes the role, its token inside
   the 10-minute confirm TTL at the confirm leg.
9. Version 0.8.1 with a CHANGELOG entry; `background.md` records where each change came from.

## Out of scope

- The project-access clock (`stand-facts.md` "Games claim", the paragraph in `rules.md`): KING-24117
  (`22e93f07`, 2026-12-01) refreshes the session on a claim miss, throttled 30 s, so neither
  "15 minutes" nor the 24 h access-token TTL is the answer. Needs a stand probe; only the code name
  in that paragraph changes now.
- The connector hiding `outputSchema` (an observation, not checkable in code).
- The "Appendix E" preview-only `sem` case (needs its source plan).
- The fictional `kinoa_widget_*` examples keep `game_id`: it is still a real argument name.
- The `stand-facts.md` header "verified at `bf41280`" stays: its games-claim line is not verified.

## Approaches

- **Check 24: replace `game_id` with `project_id`** — rejected: half the tools still take `game_id`.
- **Check 24: read both names (picked)** — one regex alternation, same message shape.
- **Item 7: a second probe shape (`len<N>_…`)** — rejected: patterns differ per field, so no one
  shape is safe; "not reachable" is honest and needs no script change.

## Tests (first)

- check 24 flags a `project_id` and a `target_project_id` that are no §0 value, and accepts a
  `project_id` handle §0 names.
- check-distribution flags a real-looking uuid after `project_id` and passes a fictional one.
- the doc tests that pin rule text (if any) follow the new wording.
