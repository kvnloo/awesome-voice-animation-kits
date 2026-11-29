# Contribution Guidelines

Please note that this project is released with a [Contributor Code of Conduct](code-of-conduct.md). By participating in this project you agree to abide by its terms.

## Inclusion criterion

An entry must ship, out of the box, a ready-made animated visual whose job is to show a voice/agent conversation state: a voice orb, a speaking/listening/thinking indicator, or a waveform/bar visualizer driven by live mic or agent speech.

- Engines, shaders, motion libraries, SDKs without visuals and chat kits are out, even if you could build an orb with them.
- Thinking/loading indicators count only if they were made for AI agent presence.
- For a big kit, add only its voice component(s) and link the component page.

## Adding an entry

- One pull request per entry.
- Add a row to the right section of `README.md`: `Name — what it shows · component · framework · licence`.
- Add the entry to `data/libraries.json` with `component`, `licence`, `evidence_image`, `evidence_note` and today's `verified_at`.
- Add a small preview under `media/` (webp or jpg, 80 KB or less). Use README media only from a permissively licensed repo; otherwise take your own screenshot of the public demo.

## Layers

A layer builds on the kits above. It belongs under **Layers** only if it keeps each base library's look and API and adds capabilities on top.

## Removing an entry

Open an issue or pull request if a project is archived, unreachable, its licence changed, or its animation no longer shows a voice/agent state.
