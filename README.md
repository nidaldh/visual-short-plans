# visual-short-plans

A Claude Code skill for people who are tired of reading long plans.

It tells Claude to show you something to look at, use very few words, and ask for one decision at a time.

| When Claude presents | You get |
| --- | --- |
| A plan | Rough screens, short cards or a picture. The long version is one link away. |
| A screen change | Before and after, with the changes numbered. |
| Finished work | Real screenshots, then what passed, what was not tried, and its advice. |
| A decision | One question, a concrete example, two options and a recommendation. |

## Install

In Claude Code:

```
/plugin marketplace add nidaldh/visual-short-plans
```

```
/plugin install visual-short-plans@visual-short-plans
```

Or copy only the skill:

```bash
git clone https://github.com/nidaldh/visual-short-plans.git
mkdir -p ~/.claude/skills
cp -R visual-short-plans/skills/visual-short-plans ~/.claude/skills/
```

## Use

Claude picks the skill up when it is about to present a plan, a design, a report or a decision. To call it yourself after a plugin install:

```
/visual-short-plans:visual-short-plans
```

If you copied only the skill, it is `/visual-short-plans`.

## Make it yours

The rules are plain text in [SKILL.md](skills/visual-short-plans/SKILL.md). Copy the skill, then change the language, the message length or the example to suit you.

## License

[MIT](LICENSE)
