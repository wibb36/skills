# Skills

Three experimental [Agent Skills](https://agentskills.io/specification) for authoring, evaluation and research. The repository maintainers review contributions and own releases.

| Skill | Status | Purpose |
| --- | --- | --- |
| [skill-create](skills/skill-create/SKILL.md) | Experimental | Turn a recurring procedure into a self-contained skill with a clear scope. |
| [skill-evaluate](skills/skill-evaluate/SKILL.md) | Experimental | Compare task outcomes and selection against a control. |
| [research](skills/research/SKILL.md) | Experimental | Check claims against primary sources and reconcile conflicting evidence. |

## Manual review only

Installation and automatic activation are disabled. Keep packages outside discovery directories. The [Codex](AGENTS.md) and [Claude Code](CLAUDE.md) instructions require an explicit request for a named package. For example, ask the client to read `skills/research/SKILL.md` and apply it to two supplied public reports. Check the citations and calculations yourself. These drafts contain no executable code and grant no tool permissions.

## Contributing

Read the [authoring guide](docs/authoring.md) and [contribution policy](https://github.com/wibb36/.github/blob/516fd3766d5555f768769af51bbe85be9656b50c/CONTRIBUTING.md). Discuss proposed changes and reference one repository issue in each commit. Open a typed branch such as `docs/clarify-scope` against `canary`. Include a dedicated `Refs #N` line with the actual issue number in the PR body. Supply synthetic examples, validation results and provenance. A maintainer reviews changes before promotion from `canary` to `main`.

Report vulnerabilities privately under the [security policy](https://github.com/wibb36/.github/blob/516fd3766d5555f768769af51bbe85be9656b50c/SECURITY.md).

## License

Original content is licensed under [Apache-2.0](LICENSE). Each package includes the full license. Preserve applicable third-party notices.
