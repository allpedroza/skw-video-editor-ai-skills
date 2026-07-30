# SKW Video Editor AI Skills

An open editorial system for agents working with real footage in [Palmier Pro](https://github.com/palmier-io/palmier-pro) or another nonlinear editor.

The first skill, `skw-video-editorial`, connects business outcomes to storytelling, beat maps, decupagem, footage selection, contemporary edit rhythm, lettering, sound design, social brand manifestos, continuity, and quality control.

## Install

Copy the skill into a directory scanned by your agent:

```bash
git clone https://github.com/allpedroza/skw-video-editor-ai-skills.git
cp -R skw-video-editor-ai-skills/skills/skw-video-editorial ~/.codex/skills/
```

Restart the agent host, then invoke:

```text
Use $skw-video-editorial to create a case-film brief and Palmier Pro assembly plan.
```

## Contents

```text
skills/skw-video-editorial/
├── SKILL.md
├── agents/openai.yaml
├── references/
│   ├── video-types.md
│   ├── storytelling.md
│   ├── decupagem.md
│   ├── rhythm-lettering.md
│   ├── sound-design.md
│   ├── palmier-pro.md
│   ├── social-brand-manifesto.md
│   └── quality-control.md
└── assets/
    ├── brief-template.md
    ├── shot-plan-template.md
    ├── social-manifesto-template.md
    └── edit-map-template.md
```

## Principles

- Start with the result the video must enable.
- Give every shot a narrative duty.
- Use rhythm as changing density, not constant speed.
- Let sound and silence shape picture decisions.
- Treat lettering as argument, not description.
- Never invent performance results or describe footage without inspecting it.

## Attribution

This project is an original synthesis informed by public filmmaking and agent-skill projects. See [SOURCES.md](SOURCES.md) for acknowledgements and upstream licenses. No dependency on those repositories is required.

## License

MIT
