# Authoring portable skills

Start with the [Agent Skills specification](https://agentskills.io/specification). Choose a task with a verifiable outcome that another project can reproduce.

## Package contract

- Match the required `name` to the parent directory. Use 1–64 lowercase letters, digits and single interior hyphens.
- Write a required `description` of 1–1,024 characters that explains what the skill does and when to use it. Distinguish it from nearby tasks.
- Begin `SKILL.md` with YAML frontmatter delimited by `---`. Follow it with concise Markdown covering inputs, decisions, expected output and verification.
- State unusual prerequisites in the optional `compatibility` field, up to 500 characters. Document any side effects before the step that causes them.
- Use relative paths within the package. Keep longer references separate and make scripts explicit about their inputs, outputs and failure modes.

## Review checklist

1. Validate the directory against the specification. Check that every referenced resource is included and that the folder works outside its original checkout.
2. Compare the same task with and without the skill in fresh sessions. Report observable results and check a near miss for unwanted activation.
3. Inspect every file for credentials, identifying details and machine-specific paths. Use redistributable examples and preserve required notices.

## Distribution

Use Apache-2.0 for original work. Set the optional Agent Skills field `license: Apache-2.0` as a repository convention and include the full LICENSE in each directory. Retain applicable third-party licenses, attribution and NOTICE content. Mark changes to upstream files and record origin, immutable revision and permission before reuse. Decline material with uncertain rights. Obtain rights-holder clearance before publication.

For each proposed change record the task, client and version, inputs, baseline, observed outputs, limitations and reviewer. Use public synthetic fixtures. Distinguish forced use from automatic selection. Document failures and report only measured comparisons. Review the complete export from a clean directory, including hidden files, executable modes and linked assets. Exclude links and unpublished dependencies.

A release identifies an immutable commit, package path, version and digest. Review permission changes separately. Use the private reporting channel in the [security policy](https://github.com/wibb36/.github/blob/516fd3766d5555f768769af51bbe85be9656b50c/SECURITY.md). Withdraw affected versions, notify consumers and direct them to a reviewed replacement. Disconnected copies need local action.
