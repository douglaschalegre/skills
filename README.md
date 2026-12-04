# Skills

My reusable agent skills, starting with selected skills from `~/.agents/skills`.

## Available skills

| Skill | Purpose |
| --- | --- |
| [tell-the-story-of-changes](tell-the-story-of-changes/SKILL.md) | Write compact pull request descriptions in Brazilian Portuguese using a fixed template. |
| [summon-a-review](summon-a-review/SKILL.md) | Open pull requests against the source branch, assign yourself, and write the body with tell-the-story-of-changes. |
| [cast-review-remarks](cast-review-remarks/SKILL.md) | Add pull request review comments and reply to review threads with context from the code. |
| [make-bugs-confess](make-bugs-confess/SKILL.md) | Investigate bugs in waves, test a simple fix, and compare it with an independent how and why analysis. |
| [conjure-a-local-review](conjure-a-local-review/SKILL.md) | Review ticket scope, architecture, blast radius, and new code complexity locally before offering to publish findings. |
| [seal-the-changes](seal-the-changes/SKILL.md) | Split local changes by responsibility and create well-explained Conventional Commits. |

## Install a skill

Install with the [skills CLI](https://skills.sh/docs):

```sh
npx skills add douglaschalegre/skills --skill tell-the-story-of-changes
npx skills add douglaschalegre/skills --skill summon-a-review
npx skills add douglaschalegre/skills --skill cast-review-remarks
npx skills add douglaschalegre/skills --skill make-bugs-confess
npx skills add douglaschalegre/skills --skill conjure-a-local-review
npx skills add douglaschalegre/skills --skill seal-the-changes
```

Or install manually.

Clone this repository:

```sh
git clone https://github.com/douglaschalegre/skills.git
```

Copy the skill into your local skills directory:

```sh
mkdir -p ~/.agents/skills
cp -R skills/tell-the-story-of-changes ~/.agents/skills/
cp -R skills/summon-a-review ~/.agents/skills/
cp -R skills/cast-review-remarks ~/.agents/skills/
cp -R skills/make-bugs-confess ~/.agents/skills/
cp -R skills/conjure-a-local-review ~/.agents/skills/
cp -R skills/seal-the-changes ~/.agents/skills/
```

[summon-a-review](summon-a-review/SKILL.md) requires [tell-the-story-of-changes](tell-the-story-of-changes/SKILL.md). Install both to use the full workflow.

[make-bugs-confess](make-bugs-confess/SKILL.md) requires [principle-subtract-before-you-add](https://github.com/cursor/plugins/blob/main/pstack/skills/principle-subtract-before-you-add/SKILL.md), [how](https://github.com/cursor/plugins/blob/main/pstack/skills/how/SKILL.md), and [why](https://github.com/cursor/plugins/blob/main/pstack/skills/why/SKILL.md), plus support for independent agents. These dependencies are not bundled in this repository.

[conjure-a-local-review](conjure-a-local-review/SKILL.md) uses the Atlassian MCP, [blast-radius](https://github.com/cursor/plugins/blob/main/pstack/skills/blast-radius/SKILL.md), and [principle-build-the-lever](https://github.com/cursor/plugins/blob/main/harness/pstack/claude-code/skills/principle-build-the-lever/SKILL.md). Publishing findings after the local review requires explicit authorization and [cast-review-remarks](cast-review-remarks/SKILL.md).

If a skill is already installed, back it up before replacing it.

## Add a skill

Place each skill in `<skill-name>/` at the repository root, including its `SKILL.md` and any supporting files. Add it to the table above.
