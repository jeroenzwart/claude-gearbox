<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="brand/gearbox-horizontal-on-dark.svg">
    <img src="brand/gearbox-horizontal.svg" alt="gearbox" width="420">
  </picture>
</p>

<h1 align="center">Developing gearbox</h1>

---

gearbox is a Claude Code mod that judges each prompt and recommends a reasoning effort. The [README](README.md) says
what it does for users; this page is for changing, testing and releasing it. *The engine* below is the part of Claude
Code that runs mods, and `$` is the interface it gives them.

## Layout

| Path | What it is |
|---|---|
| `.claude-plugin/plugin.json` | The manifest: name, description, license, and the path to the state contract |
| `.claude-plugin/types/` | API typings and a `tsconfig.json`, written by the engine each time it loads the mod; do not edit |
| `hooks/hooks.json` | Points the engine at the hooks module |
| `hooks/register.tsx` | The mod itself: every hook, the classifier, the question dialog and the `/gearbox` command |
| `types/index.d.ts` | The `$.state` contract: every `$.state` value gearbox keeps, with its type |
| `tests/register.test.ts` | Tests against a stand-in engine, through `claude-code/testing` |
| `.claude-plugin/marketplace.json` | Lists the mod, so that it can be installed from GitHub |
| `.github/workflows/test.yml` | The checks that GitHub Actions runs |
| `.shipmarkrc.yml` | The ShipMark release configuration |
| `CHANGELOG.md` | Written by ShipMark at each release; do not edit |
| `tsconfig.json` | Extends the engine's generated `tsconfig.json` |
| `brand/` | The logo kit; `python3 brand/source/build.py` writes the SVG masters again |

## Running it while you work

Load the folder with `claude --plugin-dir .`, or through `CLAUDE_CODE_PLUGIN_DIRS` (see the
[README](README.md#install)). An interactive session watches the folder and reloads the module after you save. A session
hosted by the desktop app does so only if `CLAUDE_CODE_PLUGIN_DIR_WATCH=1` is also set in the `env` block of
`~/.claude/settings.json`. A reload runs `register` and `session.start` again: `$.state` and `$.store` survive it, the
module's own variables start over.

When a hook fails, the transcript shows one dim line naming the hook and the reason. `claude --debug` logs every
occurrence.

## Before you push

A push to `main` is what users get: `plugin.json` carries no version, so Claude Code sees every new commit on the
default branch as an update. Keep `main` working, and revert a bad commit there. Before each push:

1. Run the three checks below.
2. Try the change in a live session, because the tests use a stand-in for the engine.
3. Commit with [Conventional Commits](https://www.conventionalcommits.org): `feat:` bumps the minor version, `fix:` the
   patch, a `!` or `BREAKING CHANGE:` the major.

In a fresh clone, load the mod once before you run the checks: the type-check needs `.claude-plugin/types/`, which the
engine writes when it loads the mod.

```bash
claude plugin validate .
```

```bash
claude plugin test .
```

```bash
npx -y -p typescript@5.6.3 tsc -p . --noEmit
```

`validate` reads the manifest and the module and lists what the engine would refuse. Expect warnings about a missing
`version` and `author` in `plugin.json` and a missing description in `marketplace.json`; look into any other.

GitHub Actions runs `validate` and `test` on every pull request and on `main`, pinned to one Claude Code release
(`.github/workflows/test.yml`); after checking a newer one locally, raise `CLAUDE_CODE_VERSION` there and the version
under Install in the README. They need no Claude account. The type-check does not run there, because CI never loads the
mod and so has no generated types.

## Releasing

A release labels what is already on `main`. It goes through [ShipMark](https://github.com/grazulex/shipmark)
(`shipmark`), which is configured in `.shipmarkrc.yml` and needs the GitHub CLI (`gh`), signed in.

1. Push your commits and wait until the Test workflow passes. ShipMark pushes too, so an unpushed commit would reach
   users unchecked.
2. See what would ship:

   ```bash
   shipmark status
   ```

   For a full preview:

   ```bash
   shipmark release --ci auto --create-release --dry-run
   ```

3. Release:

   ```bash
   shipmark release --ci auto --create-release
   ```

   With `--ci auto` it picks the version from the commits and does not ask for confirmation; without it, ShipMark asks
   you for the version. It then writes `CHANGELOG.md`, commits `chore(release): <version>`, tags `v<version>`, pushes
   both and creates the GitHub release.

## How it works

All runtime code is in `hooks/register.tsx`. A prompt passes through four hooks. Most of the work happens in the second
and not at `prompt.submit`, because a model request is the first moment the session's effort and model are known. That
is why the question interrupts a turn that is already running.

1. **`prompt.submit`** marks the prompt as pending. It skips slash commands, meta prompts, prompts sent mid-turn,
   prompts of fewer than `MINIMUM_WORD_COUNT` words, prompts made only of confirmation words, and everything while the
   mode is `off`.
2. **`turn.step`** wraps every model request (a *step*).
   - *Main loop, before the request:* it records the session's own effort and model; a change in either clears
     gearbox's pick for it. It then judges the prompt (next section) and sends the request with gearbox's pick.
   - *Main loop, after the response:* `recordStepUsage` adds the output tokens to the tally of steps below, at or above
     the session's effort, and measures [the prompt cache](#the-prompt-cache).
   - *Subagent:* `lightenSubagent` caps an `Explore` agent (`LIGHT_AGENT_TYPES`) at `low`, unless the mode is `off`. An
     agent that `$.agent.list` does not list yet is looked up again at its next step.
3. **`tool.call`** counts the failing tool calls of the main loop.
4. **`classic.PostToolUse`** should carry the effort level that was applied. A level below the one gearbox sent is
   stored as that model's ceiling, and gearbox's pick is lowered to it. A level equal to the session's own setting
   proves nothing and is ignored, so a session that already runs at the ceiling never learns it. The engine has been
   seen skipping this hook when another plugin's hook ran first; then no ceiling is learned at all.

### Judging a prompt

`turn.step` calls these functions before it sends the request:

1. **`assessTurn`** judges the pending prompt. Without one it looks again only mid-turn, once, after
   `FAILED_TOOL_CALL_THRESHOLD` failing tool calls.
2. **`classify`** asks Haiku at low effort for one line: effort or `KEEP`, model tier, language code and a short reason.
   It sends only the start of a long prompt, so a question below a long paste is not seen, and as context the last
   `CONTEXT_MESSAGE_COUNT` messages, each cut short. `parseClassification` reads the line by position: it ignores case
   and punctuation and allows words to be missing at the end, but not another word order. An unreadable answer, or none
   within `MODEL_TIMEOUT_MS`, gives no recommendation and no message, and still counts as a judged prompt in `stats`.
3. **`recommend`** turns the classification into a recommendation, or none. With model switching on, it picks the model
   first. It then caps the effort at the ceiling known for the target model. The shift policy applies to the model tier
   and the effort separately:
   - *New prompt:* up by any amount, down by two levels or more. The effort may also go down one level if that returns
     it to the session's own setting. The model may not, because every model switch costs the prompt cache; that leaves
     only Opus to Haiku.
   - *New prompt, while shifts drop the cache and it is still warm* (`isDownshiftFree`): up only.
   - *Second look mid-turn:* up only.

   A recommendation equal to the one last declined or left unanswered is dropped.
4. **`adviseSwitch`** applies the recommendation in `auto` mode, with a toast. In `ask` mode `askToSwitch` asks with
   `$.ui.ask`, Claude Code's own question dialog: the reason in front of the question and three options.
   - The recommended option and *auto-adjust* both apply the recommendation; the second also sets the mode to `auto`.
   - An effort typed under *Other* is applied instead.
   - *Keep* and any other text count as declined.
   - Without an answer the effort stays as it is, and no decline is counted. `$.ui.ask` rejects when the dialog
     is dismissed, and in a `claude -p` run, where nobody can answer; gearbox treats any other error the same way.

   Declines in a row are counted per project and direction (`recordDecision`). At `DECLINE_LIMIT` gearbox stops
   asking in that direction in that project until `/gearbox reset`; it still classifies. An accept before that sets the
   count back to zero.

A pick lasts until another shift, a changed session setting, `off` or `reset` replaces it; `--model off` ends only the
model pick. A shift is measured from the current pick, not from the session's own setting.

### The prompt cache

A shift could make the next request read the conversation uncached, so `recordStepUsage` measures it. It compares a step
with the previous one if the effort changed, the model did not, and at most `WARM_CACHE_MS` passed. A request that read
less than half (`CACHE_BREAK_SHARE`) of what the previous step had cached counts as a dropped cache.

Once more than half of the measured shifts dropped the cache, `isDownshiftFree` allows a shift down only after
`COLD_CACHE_MS` without a response. The evidence is one tally for all projects and models, without a minimum, so a
single bad first shift is enough. A shift down after that wait is not measured, so in practice only shifts up that keep
the cache, or `/gearbox reset`, lift the guard.

The two times differ because Claude Code normally caches for one hour, but some sessions cache for five minutes only.
Within five minutes a cache cannot have expired by itself; after an hour there is none left to lose.

### Command and status line

`command.run` answers `/gearbox`; `session.start` registers the command with its description in the active language and
draws the status line. The status line holds only the `▟` icon: `$.ui.status` takes text, so the brand symbol cannot be
drawn there. gearbox clears it when the icon is hidden or the mode is `off`.

`/gearbox stats` estimates the output tokens saved (`estimateExtraTokens`) by comparing the average step at gearbox's
lower effort with the average at the session's own. Light prompts produce short answers at any effort, so the estimate
runs high.

### State

Session values that must survive a reload are `$.state` atoms; `types/index.d.ts` lists them. They end with the session,
which is why `auto` mode, the ceilings and `stats` do not carry over. The module's own variables hold the rest, such as
the pending prompt, the last step and the detected conversation language.

`$.store` persists across sessions and holds the chosen language, a hidden icon, the cache evidence (`cacheEvidence`:
shifts measured and how many dropped the cache) and, per project, the declines in a row (`declines:<cwd>`).

`/gearbox reset` clears gearbox's effort and model pick, the last declined recommendation, this project's declines and
the cache evidence. Everything else stays, the ceilings and the statistics included.

### Texts

The question dialog, the status and the command answers come from `TEXTS`, one entry per language. Three texts do not:
the dialog header `Effort`, the toast prefix `effort →`, and the reason, which Haiku writes. The active language is the
one set with `--language`, otherwise the language the classifier detected in the conversation, otherwise Claude's
`language` setting, otherwise English.

To add a language:

1. Add its code to the `Language` type.
2. Add an entry to `TEXTS` and `LANGUAGE_NAMES_IN_ENGLISH`.
3. Add its code and names to `LANGUAGE_NAMES`, with the spellings a user or Haiku may use.
4. Add the code to the list in every `description` and `languageInvalid` text.
5. Add its confirmation words to `CONFIRMATION_WORDS`.
6. Add it to the language lists in the README.

## Tests

`tests/register.test.ts` holds one stand-in engine, `standInEngine`, that answers every `$` call the mod makes and
records what the mod sent and asked. The `StandIn` type at the top of the file lists what a test can set. The helpers
below it start the mod, run a step, submit a prompt, run the command and fail a tool call.

Classifier answers are plain strings in the one-line format the classifier prompt asks for, for example
`'xhigh opus nl raakt meerdere lagen.'`; a bare `'xhigh'` works too, because words may be missing at the end.

## Not yet verified in a live session

The tests cover the logic against stand-ins. These points depend on the real engine and are not confirmed yet. Remove a
row, and its line under "Known limits" in the README, once it is confirmed.

| Assumption | What depends on it | How to check |
|---|---|---|
| Haiku answers in the one-line format | Every recommendation | See the next row: a dialog with a sensible reason proves both |
| The question dialog shows when it is asked from a turn step | `ask` mode | Set the effort to `max` and send a simple question of at least four words. No dialog, but one asked and none accepted or declined in `/gearbox stats`, means that it failed |
| `turn.step` sees a subagent's requests with its `agentId` (the API typings say so), and `$.agent.list` lists the agent by then | Low effort for `Explore` | Set the effort above `low`, let an Explore agent run, then read the lightened steps in `/gearbox stats` |
| The cache survives a shift on Opus and in an interactive session. In print mode on Haiku 5.5, with Claude Code 2.1.311, it did: each request after `high` → `low` → `high` read all 61,000 cached tokens | Shifts down | Log `cacheEvidence` in `recordStepUsage` for the test and shift within five minutes of the last response: `shifts` must go up and `breaks` must not. A 0 in `/gearbox stats` proves nothing, because it also shows when nothing was measured |
| `classic.PostToolUse` reports the effort after gearbox's rewrite | Ceiling detection | Accept an effort above what the model runs; after a tool call, `/gearbox` shows the lower one |
| A model id made by swapping the family is accepted. If not, requests may fail until `/gearbox --model off` | `--model on` | Accept a model recommendation and see whether the request succeeds |
