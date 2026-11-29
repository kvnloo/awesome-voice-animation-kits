# Contribution Guidelines

Please note that this project is released with a [Contributor Code of Conduct](code-of-conduct.md). By participating in this project you agree to abide by its terms.

## Adding an entry

- One pull request per entry.
- The library must draw something for a voice or agent state (orb, waveform, presence or thinking indicator), or be a runtime that such libraries are built on.
- It must be public and reachable: a repository or a live site.
- Use the format `- [Name](link) - What it renders. `Framework · Licence``, and keep entries alphabetical inside their section.
- Add the same entry to `data/libraries.json` with `source: "web"` and today's `verified_at`.
- Say in the pull request how you checked it (repository link, licence file, demo).

## Layers

A layer extends other kits instead of replacing them. It belongs under **Layers** only if it keeps each base library's look, motion and API idioms and adds capabilities through adapters.

## Removing an entry

Open an issue or pull request if a project is archived, unreachable or its licence changed.
