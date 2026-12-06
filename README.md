# nippo-skill

An [agent skill](https://agentskills.io) that teaches a coding agent to
write videos with [nippo](https://github.com/HerringtonDarkholme/nippo), a
code-first video library in [hd](https://github.com/HerringtonDarkholme/hd-lang).
It covers the model, the loop of checking a few frames before rendering,
the API by job, and the mistakes the compiler doesn't catch.

## Install

Install it with the hd-lang skill, since nippo code is hd:

```sh
npx skills add HerringtonDarkholme/hd-skill
npx skills add HerringtonDarkholme/nippo-skill
```

Or copy `skills/nippo/` into your agent's skills folder (`.claude/skills/`
for Claude Code, `.agents/skills/` for others).

## What is inside

```text
skills/nippo/
  SKILL.md        the model, starting a project, the check-and-look loop, mistakes
  api.md          every name in dep.nippo, grouped by what it does
  examples/       three complete videos: a title card, scenes, and media
checks/           a project that runs the examples against a nippo release
```

## Every example is checked

`checks/` is a nippo project whose videos are the skill's examples. It
depends on the nippo release the skill is written for, and CI runs it on
every push and weekly:

```sh
cd checks
hd fetch          # nippo, and its renderer for this machine
./check.sh        # hd check, hd test, nippo's checks, and a frame of each in build/
```

It needs `ffmpeg`, and a GPU for the frames. To check against a nippo
checkout instead of the release, point `nippo` in `checks/hd.toml` at it
by path.
