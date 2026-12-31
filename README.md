# cdsf: design, faces

**The faces of virtual actors.** Each face with its character, so that every generator shows the same person.

## Border

- **Belongs here:** permanent facial traits, hair, distinguishing marks, baseline expression, gaze, head pose, eyewear and framing attire for virtual actors.
- **Does not belong here:** voices (`cdsv`); writing tone (`cdst`); scene lighting, camera lens, framing and medium (`cdsi`); motion timing (`cdsm`); org marks and avatars (`cdsb`); rendering per request (`cgs`) or live capture (`cst`).

## Layout

| Path | Holds |
|---|---|
| [`form.toml`](form.toml) | what can be decided for a face |
| [`guide.md`](guide.md) | how to describe a face well and where the form comes from |
| [`entries/`](entries/README.md) | one folder per actor (`entry.toml`, `words.md`, `examples/`); subfolders are sublevels |
| [`shared/`](shared/README.md) | reusable states or looks combined with any entry (`<actor> + tired`) |

The shared layout, concept and feedback loop are in `cds` (`cds/docs/CONCEPT.md`, `cds/docs/LAYOUT.md`, `cds/docs/LOOP.md`).

`cds check .` checks this repository; `cds` comes from <https://git.corbet.ch/corbet-design/cln-cds>.
