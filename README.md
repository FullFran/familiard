<p align="center"><img src="assets/logo.png" alt="familiard logo" width="120" height="120"></p>

# familiard

A very light desktop pet that lives on your screen. It can be dragged between monitors,
lets clicks through its transparent areas, and reacts to your coding agents: working,
waiting for you, celebrating when they finish. Left alone it looks around, goes for a stroll
and dozes off. Early stage.

Download your system's archive from
[Releases](https://github.com/FullFran/familiard/releases/latest), unpack it, and run:

```sh
./familiard add pets/demo    # keep it in your gallery
./familiard summon           # and bring it out
```

With Rust installed, you can also use
`cargo install --git https://github.com/FullFran/familiard familiard`.

The binaries are not signed yet. Windows may warn before running them, and macOS needs
`xattr -d com.apple.quarantine familiard` first.

**Let your AI agent do it.** Tell Claude Code, Codex or any agent that reads skills:

> Follow https://github.com/FullFran/familiard/blob/main/skills/familiard-setup/SKILL.md to
> install familiard, use my pet and connect my agents.

To install the skill for good, copy `skills/familiard-setup` to `~/.claude/skills/`.
It asks before touching any config and backs each one up first.

## Where it runs

| Stage | Platforms | State |
| --- | --- | --- |
| `desktop` | Linux on Wayland with wlr-layer-shell: COSMIC, KDE, Sway, Hyprland | Works on COSMIC, the rest untested |
| `desktop` | Windows 10 and 11 | New: checked by CI on a real desktop, not yet by hand |
| `desktop` | GNOME, X11, macOS | Not written yet |
| `terminal` | Any truecolor terminal | Works on Linux; built for Windows and macOS by CI |

On COSMIC, a pet of about 80 frames at 120x180 measured 6 MB of memory (PSS) and 0.1% CPU while idle.
It reaches about 50 MB for a moment while it decodes the sheet at start.

## Your gallery

Keep as many pets as you like, choose a default, and bring out whichever you want, from a
terminal or from a coding agent. A pet follows every session, or only the one you bind it to.

```sh
familiard add path/to/folder     # add a pet (--as name to rename it)
familiard add petdex:elaina-3    # or one from petdex.dev (familiard search elaina)
familiard pets                   # what you have and what is open (-l; --json for scripts)
familiard summon                 # the default pet (-s)
familiard summon mochi           # any other, as many at once as you like
familiard summon moc             # part of a name is enough: the one you use most wins
familiard -si                    # choose from a list, like zi (fzf if you have it; or: pick)
familiard alias mochi gata       # another name for it
familiard summon mochi --here    # follows only the next session in this folder, then leaves
familiard summon mochi --pane    # the same for this tmux, Zellij, WezTerm or kitty pane
familiard summon mochi --name "Bug del login"   # with a caption over its head
familiard summon mochi --still   # never walks around on its own
familiard default mochi          # choose the default
familiard dismiss mochi          # send it away (-d; --all for everyone)
familiard remove mochi          # delete it from the gallery
```

To run a pet in the foreground without the gallery, in a terminal for example:
`familiard run --pet path/to/folder --stage terminal`.

## Use your ChatGPT pet

Put the spritesheet in a folder, next to a `pet.json`, and point familiard at it:

```json
{ "id": "mine", "displayName": "My pet", "spritesheetPath": "spritesheet.png" }
```

```sh
familiard add path/to/folder
familiard summon my-pet
```

Any pet in the Codex format works, version 1 or 2, with nothing added to it. [docs/pets.md](docs/pets.md) explains how to get the file
out of ChatGPT and how to draw your own.

## React to your agents

Point your agent's hooks at `familiard hook --agent <name>`:

```json
{ "hooks": { "Stop": [ { "hooks": [
  { "type": "command", "command": "familiard hook --agent claude" }
] } ] } }
```

The hook is silent, always exits 0, and only reaches this machine, and every open pet hears it. Every agent's setup is in
[docs/agents.md](docs/agents.md).

Want a pet for one piece of work rather than for everything? Run `familiard summon mochi --here`
in its folder. The next session that reports from there claims the pet, its caption says
`folder · working`, `folder · needs you` or `folder · done`, and the pet leaves when that session
ends.

## A pet for a ChatGPT conversation

ChatGPT on the web has no hooks, so there is a small extension for Firefox, Zen, Chromium, Chrome
and Brave. On a conversation, press its button to bring a pet from your gallery, named after that
conversation; no pet appears unless you do. It follows you between conversations while the sidebar
is open. It only looks at the stop button and at that conversation's state in the sidebar, never at
your messages, and makes no network requests. OpenAI does not support this, so it may break. See
[docs/browser.md](docs/browser.md).

## Architecture

Hexagonal: the domain depends on nothing, and displays, pet formats and activity sources are
adapters. A new place to show the pet is one crate. See [docs/architecture.md](docs/architecture.md).

## License

MIT. Pets you load keep their own licenses. The agent event tables are ported from
[AgentPet](https://github.com/ntd4996/agentpet) (MIT). Captions use Noto Sans, embedded in the
binary under the [SIL Open Font License](crates/caption/fonts/OFL.txt).
