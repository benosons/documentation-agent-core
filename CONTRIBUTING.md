# Contributing Guide

Thank you for wanting to improve this kit. This guide applies to the kit repository, not to projects built with the kit.

The kit ships in two languages with identical structure: `doc_en/` (English) and `doc_id/` (Indonesian). Paths below are relative to either folder.

## Ways to Contribute

* **Usage report.** You used the kit on a project and found a part that was confusing, did not fit, or led the agent astray. Open an issue with the "Usage report" template. This is the contribution needed most, because the kit is new and has not been tested on many real projects.
* **Change proposal.** You have an idea for an improvement. Open an issue with the "Change proposal" template first, so the direction is agreed before you write.
* **Pull request.** Small fixes (typos, broken links, ambiguous sentences) can go straight in. For changes to content or procedure, refer to the agreed issue.

## Pull Request Flow

1. Fork the repository, then create a branch from `main`.
2. Make one change per pull request.
3. Run the checks in "Before Submitting".
4. Open a pull request against `main` and fill in the template. Changes are merged after a maintainer approves; there are no direct pushes to `main`.
5. Write commit messages in Conventional Commits format, for example `docs: clarify the N/A rule in setup.md`.

## Content Principles That Must Hold

A pull request that breaks any of these principles will not be merged, however good its content.

1. **Neutral.** The kit must work for any type of project. Names of specific technologies, frameworks, or system shapes may only appear inside placeholders labelled `Example:`. Do not add rules or sections that only make sense for one type of project.
2. **Placeholders, not content.** The documents in `docs/` are skeletons. Do not fill them with a real project's specification, not even as an illustration.
3. **One fact, one place.** Everything has one owning document; other documents refer to it. Before adding a section, check the topic table in `docs/setup.md` section 2. If your change moves ownership of a topic, update that table.
4. **Fixed header format.** Every file in `docs/` (except `setup.md`) starts with a title, a `> **Purpose:**` line, then a `> **Status:**` line holding exactly one status value. Agents depend on this format.
5. **Fixed paths and file names.** `AGENTS.md`, `docs/setup.md`, `docs/rules.md`, `docs/plan.md`, and `memory/project-vault/active-context.md` are referenced from many places. Renaming one means updating every reference in the same pull request.
6. **Can be followed literally.** Instructions for agents are written so that two different agents would do the same thing. Avoid words like "as needed" or "where appropriate" without a criterion.
7. **Concise.** Agents read this kit in every session. Every extra sentence has a cost; add only what changes behavior.

## Before Submitting

* Every relative link in the files you changed points to a file that exists.
* Every numbered reference (for example "`plan.md` section 3") still points to the right section.
* The status lines in all documents are still readable: `grep -rn "^> \*\*Status:\*\*" doc_en/docs/ doc_id/docs/` returns 12 lines (6 per language), each with one status value.
* If you changed `docs/setup.md` or `AGENTS.md`: walk through the setup procedure from the start for at least one type of project that is not a web application (for example a CLI tool), and write the result in the pull request description.
* Add one line to `CHANGELOG.md` under "Unreleased".

## Language

Every change to content or procedure is made in both `doc_en/` and `doc_id/` in the same pull request, so the two stay identical in structure, section numbers, and IDs. If you cannot write one of the languages, say so in the pull request and a maintainer will add it. Files at the repository root are written in English.

## Contribution License

By submitting a contribution, you agree that it is licensed under the same MIT license as this repository.
