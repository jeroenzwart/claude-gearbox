<h1 align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="brand/gearbox-horizontal-on-dark.svg">
    <img src="brand/gearbox-horizontal.svg" alt="gearbox" width="420">
  </picture>
</h1>

<p align="center">The right reasoning effort for every prompt.</p>

---

gearbox is a mod for [Claude Code](https://claude.com/claude-code). A high reasoning effort spends thinking tokens that
a simple prompt does not need; a low one gives a hard prompt too little. gearbox judges your prompts, and when another
effort fits better than the one you are on, it offers to shift: take the recommended effort, keep the current one, or
let gearbox shift by itself for the rest of the session.

You benefit most when your own setting is `high` or above; [Expected savings](#expected-savings) explains why.

## Features

- Effort recommendation per prompt, with a short reason
- Ask, auto or off mode
- A second look mid-turn after repeated failing tool calls
- Optional model tier recommendation (Haiku, Sonnet, Opus)
- Low effort for Explore subagents
- Watches the prompt cache and holds back shifts down when they turn out to drop it
- Question dialog in English, Dutch, German, French and Spanish
- Session statistics, with an estimate of the tokens saved

## What it does

- **Recommends an effort per prompt.** A quick Haiku call judges the prompt, together with the last few messages, as
  `low`, `medium`, `high`, `xhigh` or `max`, and gives a reason of a few words.
- **Asks only when it matters.** It offers every shift up, but a shift down only when it is two levels or more, or when
  it returns to your own setting. Prompts under four words and prompts made only of confirmation words ("yes please go
  ahead") are not judged up front. The recommendation you last declined or closed is not repeated until a different one
  has come up.
- **Shifts by itself if you want.** Pick *auto-adjust from now on* and gearbox switches without asking, up to `max` if
  it finds that fitting, with a toast that says why. Auto mode lasts for the current session only.
- **Keeps a shift until the next one.** The new effort also applies to your later prompts in the session. To drop
  it at once, run `/gearbox off` and then `/gearbox ask`.
- **Looks again mid-turn.** After two failing tool calls in a turn, gearbox judges the prompt again, once per turn, and
  can then only recommend a step up. In ask mode the turn waits for your answer.
- **Respects your choice.** Pick another effort in the app than the one you had set there, and that replaces gearbox's
  pick. Picking the same one again changes nothing. In auto mode, gearbox may shift again on your next prompt. Decline
  three shifts down (or up) in a row in a project, and gearbox stops asking in that direction there, without a message,
  until `/gearbox reset`. It does keep judging your prompts.
- **Guards the prompt cache.** While most measured shifts drop the cached conversation, gearbox offers no shift down as
  long as that cache is warm. The first measured shift already counts, and the count covers all your projects;
  `/gearbox reset` clears it.
- **Lightens Explore subagents.** A subagent of type `Explore` only searches and reads, so gearbox runs it at `low`. It
  does this without asking, in ask mode too. Other subagents keep their effort. Only `/gearbox off` stops this.
- **Knows the model's ceiling.** If a model turns out to run a lower effort than gearbox sent, gearbox recommends
  nothing above that level for the rest of the session. It does not notice a ceiling that equals your own setting.
- **Speaks your language.** gearbox's texts use the language set with `--language`, otherwise the language of the
  conversation, then Claude's language setting, then English.

While gearbox is active, the status line shows a small `▟`, which rises like the step in the logo. Hide it with
`/gearbox --icon off`; `/gearbox` tells you the current effort.

## Install

The automated tests run on Claude Code 2.1.311; [Known limits](#known-limits) lists what they do not cover. The Haiku
calls run on the account you use Claude Code with.

### From GitHub

```text
/plugin install gearbox --marketplace jeroenzwart/claude-gearbox
```

An update brings the latest commit on `main`, not the latest release. To turn gearbox off for good, run
`claude plugin disable gearbox`; to remove it, run `claude plugin uninstall gearbox`.

### From a local clone

```bash
git clone https://github.com/jeroenzwart/claude-gearbox.git
```

For every session, including the desktop app, add the folder to `CLAUDE_CODE_PLUGIN_DIRS` in the `env` block of
`~/.claude/settings.json` (separate several folders with `:`):

```json
{
  "env": {
    "CLAUDE_CODE_PLUGIN_DIRS": "/path/to/claude-gearbox"
  }
}
```

For a single session:

```bash
claude --plugin-dir /path/to/claude-gearbox
```

### Check that it works

Start a new session; `/gearbox` then shows the status. The effort reads "unknown" until your first prompt.

## Usage

In ask mode, gearbox asks in Claude Code's own question dialog, with the reason in front of the question and three
choices: the recommended effort, keeping the current one, and *auto-adjust from now on*. Under *Other* you can type an
effort yourself, such as `high`; anything else you type counts as a decline. Closing the dialog keeps the current effort
and does not count as a decline.

| Command | What it does | Lasts |
|---|---|---|
| `/gearbox` | Shows the mode and the current effort | |
| `/gearbox ask` | Asks before every shift of the main conversation (the default) | This session |
| `/gearbox auto` | Shifts without asking | This session |
| `/gearbox off` | Stops recommending, drops gearbox's pick and leaves Explore subagents alone | This session |
| `/gearbox reset` | Drops gearbox's pick, and forgets the declined recommendations in this project and the measured cache behaviour | |
| `/gearbox stats` | Shows this session's numbers, with an estimate of the output tokens saved and added | |
| `/gearbox --language <code>` | Sets the language of gearbox's texts: `en`, `nl`, `de`, `fr`, `es`, or `auto` to follow the conversation | All sessions |
| `/gearbox --model on` | Also recommends a model tier (Haiku, Sonnet or Opus) | This session |
| `/gearbox --model off` | Recommends the effort only (the default) | This session |
| `/gearbox --icon off` | Hides the `▟` icon in the status line | All sessions |
| `/gearbox --icon on` | Shows the icon again (the default) | All sessions |

A `?` in the statistics means that no request has run at your own effort yet, so there is nothing to compare with.

## Good to know

- **Cost.** Each judged prompt costs one Haiku call at low effort, with at most 40 output tokens; a second look
  mid-turn costs another. Your prompt waits for the answer. After 3 seconds without one it goes ahead unchanged.
- **Data.** For each call, gearbox sends Haiku up to 4,000 characters of the prompt, up to 500 characters of each of the
  last six messages, and the names of the tools used. Your settings, the cache count and the declines per project path
  are kept in a file on your own computer.
- **Unattended runs.** Nobody can answer a question in a `claude -p` run, so gearbox does not shift the main
  conversation there. Each judged prompt still costs the Haiku call and the wait.
- **Model switching is off by default**, because a different model cannot reuse the prompt cache of the conversation.
  With `--model on`, gearbox guesses the id of the other model from the current one. If requests then fail,
  `/gearbox --model off` returns to your own model. Going down, it only offers Opus to Haiku, so not the way back from
  Opus to Sonnet.

## Known limits

The tests run against a stand-in for Claude Code. These parts have not been confirmed in a live session yet:

- Haiku answering in the format gearbox expects, on which every recommendation depends;
- showing the question dialog, on which ask mode depends;
- lowering the effort of Explore subagents;
- keeping the prompt cache on Opus and in interactive sessions;
- noticing a model's effort ceiling;
- switching to another model with a guessed id.

## Expected savings

gearbox saves when it shifts down: a lower effort means fewer thinking tokens. From your own setting, a shift down has
to be two levels or more, so starting from `medium` or `low` gearbox can only go up.

The amounts below are examples, not measurements. They use the
[API list prices](https://platform.claude.com/docs/en/about-claude/pricing) of December 2026 for Claude Haiku 5.5
($0.10 / $0.50 per million input / output tokens) and Claude Opus 5.5 ($4 / $20).

- **The classifier is cheap.** One call reads about 1,000 tokens and writes at most 40: roughly $0.0001, about what
  Opus charges for six output tokens. A hundred judged prompts cost about one cent.
- **A shift down pays for many calls.** If moving a simple prompt from `high` to `low` saves 2,000 thinking tokens on
  Opus, that is $0.04, the price of over 300 classifier calls.
- **A shift up costs more.** If it adds 2,000 thinking tokens on Opus, that is $0.04 extra, and the higher effort stays
  for later prompts until gearbox shifts down again. You pay for the better answer.
- **Losing the prompt cache would cost most.** Writing a 100,000-token conversation to the cache again costs about $0.80
  on Opus, twenty times the saving above. In one test, in print mode on Haiku 5.5, a shift kept the cache. Opus and
  interactive sessions are untested, so gearbox keeps checking.
- **On a Pro or Max plan** you pay no per-token price: savings show up as usage limits that last longer.

Net: gearbox saves when many prompts are simple enough to shift down from a high setting, and costs more on sessions of
hard prompts. `/gearbox stats` estimates the output tokens saved; light prompts are short anyway, so the estimate runs
high. For a better indication, run the same prompts a few times with and without gearbox and compare Claude Code's
`/cost`, which includes the Haiku calls.

## Development

See [DEVELOPMENT.md](DEVELOPMENT.md) for the layout, the tests and how the mod works inside. The logo and its usage
rules live in [brand/](brand/README.md).

## License

[MIT](LICENSE)
