# AI Code Edit Mentor Skill

A Codex skill for understanding AI-assisted code edits as guided engineering mentorship.

This skill helps an agent explain why a function, controller, service, route, module, or abstraction exists, changed, was kept, rejected, or removed. It is designed for learning: the agent reads the code path, briefs the important parts, explains the engineering judgment, and highlights the reusable concept behind the edit.

It is not a code review skill. Its purpose is to help people understand AI-generated or AI-assisted changes better and grow their own software engineering judgment.

## Install

Install the skill from this repository:

```bash
python3 ~/.codex/skills/.system/skill-installer/scripts/install-skill-from-github.py \
  --repo bowang-solutionstream/ai-code-edit-mentor-skill \
  --path ai-code-edit-mentor
```

Restart Codex after installing so the new skill appears in the available skill list.

## When To Use

Use this skill when asking an agent questions like:

- Why was this function introduced?
- Why does this controller exist instead of putting the logic in the UI or service?
- What would break if this helper were removed?
- Why did the AI choose this abstraction?
- What can I learn from this code edit as an engineer?
- Read this code path for me and brief me on what matters.

## What It Teaches

The skill asks the agent to explain:

- the responsibility owned by the code
- the boundary it protects
- a layered concept stack, from product/system reasoning down to lower-level SDE mechanisms
- the evidence behind the reasoning
- alternatives that were considered or plausibly rejected
- validation and remaining uncertainty
- one reusable engineering idea to remember

## License

MIT
