# perotheia-skills

What an agent needs to work on Theia (perotheia): the platform, its model language, a rig, a distribution, a fleet and
its updates. It is written for agents that work **from the source tree**: nothing here installs Theia as packages on a
developer's machine.

One skill, many guides. `skills/theia/SKILL.md` is the page an agent reads first; it names the guide for the task, and
the agent reads only that guide.

## Use it

```sh
git clone https://github.com/perotheia/perotheia-skills
mkdir -p ~/.claude/skills && ln -sfn "$PWD/perotheia-skills/skills/theia" ~/.claude/skills/theia
```

For one workspace only, link it under that workspace's `.claude/skills/` in the same way.

## Rules of this repository

- It is public. No key, token, password, address of a private machine, account or person's name is written here; an
  example uses invented names.
- A command in a guide was read in the source it names, or is marked "not checked". A guide older than the code is a
  fault: mend the guide.
- The security rules are not repeated here: the guide `security` points to the model, which is the one text.
