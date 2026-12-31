# Patterns: for X, use Y

The shared path for each thing this repo does more than one way. Written by the code-pattern sweep
(light pass, 2026-12-25, head `01d8de3`, covering PRs #1–#30; full pass, 2026-12-27, head `5fe1589`,
whole-repo scan, no code merged since the light pass; light passes 2026-12-28, head `4358208`,
2026-12-29, head `a728e90`, 2026-12-30, head `04c72f3`, and 2026-12-31, head `aacd0fe`: no code
merged since the full pass, #33–#36 were docs only).
Evidence is an AST scan plus reading; the counts are parallel implementations found, not a verdict
on any one.

Rule of thumb for every entry: add a caller, never a copy. When the shared module does not fit,
extend it in its own PR and say why in the PR body.

## For deciding what a message deserves, use `scripts/triage.py`

- **Module / call:** `triage.py` → Jev (TypeSafe "System One", `POST {TYPESAFE_BASE_URL}/systemone`)
  with the Claude Haiku fallback; Claude Code decides only when neither is configured.
- **Example caller:** the daemon's handle path in `scripts/slackctl.py`; `scripts/attachments.py`
  feeds it the files on a handled message.
- **Standing rule:** decide with a model, not a regex (owner, 2026-11-28). New routing, holding,
  escalation or "is this worth a reply" questions go through this path. A judgment that is not about
  one incoming message (what kind of request it is, which channel suits a person) uses the no-tools
  reader below, never a pattern match.
- **Parallel ways (2026-12-31, unchanged since 2026-12-25): 2.** `triage.py` and the Jev liveness ping in `scripts/doctor.py`
  (`doctor.py:280-296`), which restates the URL, model and timeout defaults rather than importing them.

## For a one-shot model judgment with no tools, use the reader in `scripts/staff_intake.py`

- **Module / call:** `staff_intake.reader_env()` (the environment with secrets stripped) and a
  `claude -p --tools "" --strict-mcp-config --output-format text` command fed the prompt on stdin,
  configurable by a `*_cmd` setting; a failed or unreadable answer raises `RuntimeError` and the
  caller falls back, never guesses.
- **Example caller:** `staff_intake.classify` (request class, `DEFAULT_CLASSIFY`, Opus).
- **Parallel ways (2026-12-31, unchanged since 2026-12-27): 2.** `staff_intake.py:216-240` and
  `channel_choice.py:205-212` (`_model`, `DEFAULT_CHOOSER`, Sonnet), which already imports
  `reader_env` but repeats the command template, the run and the exit check. New in the 2026-12-27
  full pass (the 2026-12-25 light pass did not list it). A third
  copy should become `staff_intake.read(cmd, prompt)` rather than another template.

## For writing a reply or note with a model, use `scripts/note_shape.py` and `slackctl.compose`

- **Module / call:** `note_shape.shape(text)` (Anthropic SDK, `claude -p --output-format json`
  fallback) for shaping owner notes; `slackctl.claude_command` / `slackctl.compose` for the
  `claude -p "/solo:slack-autoreply handle …"` run, always wrapped by `writer_auth.apply` and
  `writer_auth.run_leased`.
- **Example caller:** `scripts/owner_note.py` → `note_shape.shape`; `slackctl.run_claude`.
- **Parallel ways (2026-12-31, unchanged since 2026-12-25): 4.** `note_shape._call_api/_call_cli`, `slackctl.claude_command`,
  `scripts/eng_pickup.py:220` (own `claude -p` without `writer_auth`), `scripts/doctor.py:196`
  (pong check, builds its own command).

## For settings and secrets, use `scripts/config.py`

- **Module / call:** `config.env(name, default)`, `env_bool`, `env_int`, `env_float`, `env_list`;
  `config.CFG[...]` for the parsed set; `config.load_secrets()` loads `~/.slack-autoreply/.env`
  (the only place tokens live, per `AGENTS.md`); `config.STATE_DIR` / `config.p(name)` for paths.
- **Example caller:** `scripts/outbound.py`, `scripts/channel_choice.py` (fan-in fourteen modules).
- **Parallel ways (2026-12-31, unchanged since 2026-12-25): 10 modules read `os.environ` directly.** `slackctl.py` (about
  twenty sites: `ME_NAME` ×4, `LOG_LEVEL` ×4, `AUTOREPLY_DISPATCH` ×3, tokens, `ENG_CHANNEL`,
  `CLAUDE_CONFIG_DIR`), `doctor.py`, `triage.py:33-34`, `followups.py:23-24`, `writer_auth.py`,
  `inbound_retry.py:34`, `note_shape.py:66`, `attention/attn.py` (own `ATTN_HOME`, not
  `config.STATE_DIR`), `tools/voice_eval.py:122`. `TYPESAFE_BASE_URL`, `JEV_MODEL`,
  `TYPESAFE_API_KEY` and `CLAUDE_CONFIG_DIR` are each read with their own default in two modules.
  Not counted: `eng_pickup.py:216` and `staff_intake.py:198` copy the environment for a child
  process rather than read a setting.

## For Slack mrkdwn escaping, use `scripts/note_mrkdwn.py`

- **Module / call:** `note_mrkdwn.escape` / `unescape`, with `_protect(text, rx, tag)` /
  `_restore` hiding code fences, code spans and links while the body is rewritten.
- **Example caller:** `scripts/owner_note.py`.
- **Parallel ways (2026-12-31, unchanged since 2026-12-25): 3.** `note_mrkdwn.py:39,49` (parametrised), `outbound.py:59,71`
  (own `_CODE_FENCE`/`_CODE_SPAN`/`_SLACK_LINK` and a nested-placeholder restore loop),
  `owner_note.py:165,175` (inline regex, also hides bare URLs).

## For sending to Slack, use the daemon's `Slack` wrapper in `scripts/slackctl.py`

- **Module / call:** `slackctl.Slack` (user and bot `WebClient`s; only the user client gets
  `RateLimitErrorRetryHandler`, `slackctl.py:759`) and `outbound.compose` + `outbound.Ledger.claim`
  for the one-post-per-message guard. All fourteen `chat_*` calls (ten `chat_postMessage`, three
  `chat_update`, one `chat_getPermalink`) live in `slackctl.py`.
- **Rule it names:** `AGENTS.md` "Never send anything to Slack yourself" means: nothing outside
  the daemon's send path posts; setup and tools read only.
- **Parallel ways (2026-12-31, unchanged since 2026-12-25): 2 modules construct clients.** `slackctl.py` builds them
  in the wrapper (`:758,781`) and once outside it: `cmd_eng_report` hands a bare bot `WebClient`
  with no retry handler to `post_eng_update` (`slackctl.py:5193`). `doctor.py:93,134,154` builds its
  own read-only `WebClient`s for checks; acceptable, but they should take the wrapper's client rather
  than build their own.

## For a timestamp, use one `now_iso` (today there is none to share)

- **Proposed module / call:** `config.now_iso()` returning UTC, seconds precision, as
  `channel_choice.py:72` and `staff_intake.py:140` already do.
- **Parallel ways (2026-12-31, unchanged since 2026-12-25): 4 definitions, 2 semantics.** UTC aware: `channel_choice.py:72`,
  `staff_intake.py:140`. Local naive: `attention/attn.py:93`, `slackctl.py:71`. Timestamps
  written by one and compared by another (ledger `at` fields, pause `until`) are not comparable
  across the two. Around seventy further bare `datetime.now()` / `time.time()` uses.

## For saving JSON state, use one atomic-write helper (today there is none to share)

- **Proposed module / call:** `config.write_json(path, obj, *, mode=None)`: write `path.tmp`,
  `chmod` when asked, `os.replace`. `attachments.py:124-134` is the most careful copy (0600 from
  the first byte, unique tmp name, cleanup on failure) and the model for the helper.
- **Parallel ways (2026-12-31, unchanged since 2026-12-25): 10.** Nine write a tmp file then replace:
  `channel_choice.py:181`, `outbound.py:207`, `followups.py:106`, `attention/attn.py:127`,
  `factory_converse.py:137` (pid+thread tmp name), `slackctl.py:227,738`, `voice.py:74`,
  `attachments.py:132`; one, `slackctl.py:1773` (`mcp-allowed.json`), writes in place with no tmp.
  They differ in tmp naming (a shared `.tmp` suffix is a race between two writers), indent,
  `ensure_ascii`, and file mode.

## For a cross-process lock, use one helper (today there is none to share)

- **Proposed module / call:** `config.locked(path)` context manager over `fcntl.flock` on a
  sidecar `.lock` file, as `slackctl.py:1988` (per-conversation lock) does.
- **Parallel ways (2026-12-31, unchanged since 2026-12-25): 5.** `outbound.py:196`, `slackctl.py:727-740`,
  `slackctl.py:1988`, `factory_converse.py:145-173` (`_StoreLock`, RLock + flock), and
  `eng_pickup.py:263` (`mkdir` lock, with a stale comment "no flock on macOS"; macOS has flock).

## For retry with backoff, use `inbound_retry.backoff_s`

- **Module / call:** `scripts/inbound_retry.py` `backoff_s(attempt)`.
- **Parallel ways (2026-12-31, unchanged since 2026-12-25): 4.** `inbound_retry.py:57`, `triage.py:293-312` (own loop),
  `writer_auth.py:189`, `note_shape` (`max_retries=1`), plus fixed `time.sleep` at
  `slackctl.py:3590,4086,4502`.

## For an offline test double of Slack, use `tests/offline_harness.FakeClient`

- **Module / call:** `offline_harness.FakeClient`, `fake_init`, `check`, `msg`.
- **Example caller:** `tests/test_attachments.py` (`FakeBot(FakeClient)`).
- **Parallel ways (2026-12-31, unchanged since 2026-12-25): 2.** `offline_harness.FakeClient` and
  `tests/test_factory_converse.py:103` `FakeSlack` (own class, not derived).

## Rules that name no shared path (proposed wordings for `AGENTS.md`)

- "Never send anything to Slack yourself" → add: "the only send path is `slackctl.Slack` behind
  `outbound.compose` and the ledger claim; tools and checks construct no posting client."
- "Never put tokens anywhere but `~/.slack-autoreply/.env`" → add: "and read them only through
  `config.load_secrets()` / `config.env()`; no module reads `os.environ` for a token."
- "Decide with a model, not a regex" (owner, 2026-11-28; not yet in `AGENTS.md`) → add: "the
  decision path is `scripts/triage.py`; new routing questions are a Jev prompt change, not a
  pattern in `slackctl.py`; other one-shot judgments use the `staff_intake` reader."
