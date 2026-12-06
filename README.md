# fd-review-skill

The `fd-review` agent skill.

The review skill of the [fd skills](#the-fd-skills). A general-purpose agent skill for reviewing a pull request or merge request, on GitHub, GitLab or anywhere else. It
uses one checklist on both sides, the author before asking for review and the reviewer, so most changes merge after one
round. It tells an agent how to

- hold the bar: report only high-value findings (regressions, defects reachable from realistic use, unmet
  requirements, false claims, missing tests for new behaviour, design choices whose cost will be paid), each with a
  concrete scenario and its impact, and nothing speculative, stylistic or polish;
- put the pipeline first: never review a red or stale head, read CI's result instead of re-running it, and turn a
  check run by hand into a CI gap;
- check that the description, commit messages, comments and docs are true of the code and account for the whole diff;
- check that the user story and acceptance criteria (written with
  [fd-plan](https://github.com/flying-dice/fd-plan-skill)) are met and the `.feature` files match them, that the diff
  is one concern with no silent reverts and complete renames, and that breaking changes are declared;
- judge tests by reading them: they assert the reported behaviour at the real call site (no mutation testing);
- find regressions in narrowed predicates, deleted guards and unmigrated callers;
- flag costly design choices against the [fd-build](https://github.com/flying-dice/fd-build-skill) standard;
- cite only `file:line`s read at the reviewed head, post every finding in one pass, and keep fix rounds to the
  findings;
- keep the skill itself current as findings come in.

[`SKILL.md`](SKILL.md) is the whole skill: the bar, the author and reviewer modes, the ten-item checklist, the finding
format and a short summary shape.

## The fd skills

Four skills that work as one: plan, build, review, and the coordination that delegates them.

- [fd-plan](https://github.com/flying-dice/fd-plan-skill): what to build: product requirements, user stories, acceptance criteria, designs and decisions in a linked requirements vault.
- [fd-build](https://github.com/flying-dice/fd-build-skill): how to build it: the coding standard, per-language rules, testing and coverage, performance, and UIs with atomic design, Storybook, Karate v2 UI specs and `data-testid`s.
- [fd-review](https://github.com/flying-dice/fd-review-skill) (this skill): whether it is ready: one checklist for the author and the reviewer of a pull or merge request, reporting only high-value findings.
- [fd-coordinate](https://github.com/flying-dice/fd-coordinate-skill): how to run it: the main thread coordinates and delegates plan, build and review to workers in fresh, isolated contexts.

Stories and acceptance criteria written with fd-plan are what fd-build turns into `.feature` files before the code,
and what fd-review checks a change against. fd-coordinate is how the main thread hands each of those to a worker.
To install all four in a project:

```sh
mkdir -p .claude/skills
for s in plan build review coordinate; do
  git submodule add https://github.com/flying-dice/fd-$s-skill.git .agents/skills/fd-$s
  ln -s ../../.agents/skills/fd-$s .claude/skills/fd-$s
done
git add .gitmodules .agents/skills .claude/skills
git commit -m "Add the fd-plan, fd-build, fd-review and fd-coordinate skills"
```


## Install it in a project

The repository is one skill. Add it as a submodule in the shared skills folder, beside any other skills, and
link it for Claude Code, which reads `.claude/skills`:

```sh
git submodule add https://github.com/flying-dice/fd-review-skill.git .agents/skills/fd-review
mkdir -p .claude/skills
ln -s ../../.agents/skills/fd-review .claude/skills/fd-review
git add .gitmodules .agents/skills/fd-review .claude/skills/fd-review
git commit -m "Add the fd-review skill"
```

Agents that read `.agents/skills` (Codex and others) find it there; Claude Code finds it through the link.
Both read the same files.

Anyone cloning the project gets the skill with

```sh
git clone --recurse-submodules <project repository>
# or, in an existing clone
git submodule update --init .agents/skills/fd-review
```

## Update it

A project pins one commit of the skill. To move it to the latest:

```sh
git submodule update --remote .agents/skills/fd-review
git add .agents/skills/fd-review
git commit -m "Update the fd-review skill"
```

To pick up a pin someone else committed, run `git pull` and then `git submodule update`.

## Remove it

```sh
git rm .agents/skills/fd-review .claude/skills/fd-review
rm -rf .git/modules/.agents/skills/fd-review
git commit -m "Remove the fd-review skill"
```

## Change the skill

Edit it here, not inside a project's submodule, and push to `main`; projects pick it up when they update. Keep it
light: add a checklist item only when the same kind of finding has come up on more than one change, and remove one
that produces noise.

## Licence

MIT or Apache-2.0, at your option: [LICENSE-MIT](LICENSE-MIT), [LICENSE-APACHE](LICENSE-APACHE).
