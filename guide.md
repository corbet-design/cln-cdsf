# How to describe faces

## 1. What this category decides, and its border

`cdsf` describes virtual actors: their essence, permanent facial traits, configural spacing, hair, marks, baseline expression and framing attire, so every generator shows the same person.

The border with neighbours:
- **Voice (`cdsv`):** how the person sounds (`age`, `gender`, `pitch`, `pace`).
- **Tone (`cdst`):** what words they say and how they write.
- **Images (`cdsi`):** lighting, camera lens, shot size, camera angle and visual medium (photograph, illustration, 3D render).
- **Motion (`cdsm`):** timing, cuts and camera movement.
- **Humour (`cdsh`):** comic persona, mechanism, sharpness and play signal.
- **Brand (`cdsb`):** organisation marks and core colours.

## 2. The five fields to start with

Start with the `essence` group (`character`, `signature`, `never`) — it alone makes an entry usable and mixable. When adding concrete traits from `overview`, start with these five:

1. `age` (in years)
2. `presentation` (`feminine`, `masculine`, `androgynous`, or open)
3. `skin-tone` (`very-light` to `very-deep`, or open)
4. `face-shape` (`oval`, `round`, `square`, `oblong`, `heart`, `diamond`, `triangle`)
5. `proportions` (`close-set-eyes`, `wide-set-eyes`, `high-forehead`, `compact-midface`, ...)

Fill `build`, `skin-undertone`, `eye-colour`, `hairline`, `hair-colour`, `hair-texture` and `hair-style` beside them to complete `overview`. When `hairline = "bald"` (no head hair at all), omit `hair-colour`, `hair-texture` and `hair-style` (or list them in `clear` in a sublevel); for crown or temple loss with remaining side or back hair, use `hairline = "receding"` (or an open value) and keep the hair fields.

## 3. How to describe one well

Two faces with identical single-feature measures still look like different people because human recognition relies on **configural spacing** (especially low-variance distances like eye separation) and **deviations from the average face**. Capture that contrast in `signature` and `proportions`, not by listing every wrinkle equally.

- **What fields do best:** pin down repeatable facts that must not drift (`age`, `skin-tone`, `proportions`, `eye-colour`, `hairline`, `gaze`, `eyewear`). `eyelids`, `mouth-state`, `gaze` and `head-yaw` are `open = false` so `check = "code"` stays unambiguous; put subtle head tilt or gaze nuance in `words.md` or an example.
- **What makers say alike about prompting:** use concrete physical details instead of empty buzzwords (`"masterpiece"`, `"8K"`); anchor identity in reference images (`examples/`) and repeat `identity = true` traits verbatim across scenes; and favour positive descriptions by default because several image models (FLUX, Gemini/Imagen) mishandle `"no ..."` or `"not ..."` — keep `never` in the entry for reviews and checks, and leave explicit `"do not..."` preservation syntax (such as OpenAI `GPT-Image-2.6`) to model profiles.
- **What `words.md` does better:** resting facial habit, asymmetry (one lid lower, crooked half-smile) and character bearing that cannot be reduced to tags.
- **What examples do better than both:** exact facial geometry, skin undertone and micro-expressions. For `identity = true` traits, use evenly lit views across angles without sunglasses; for `expression`, `gaze` or `head-yaw`, use frames showing that state. In `example.toml`, list only the fields shown in `shows` and state in `note` both **what counts** and **what to ignore** (use `like = false` for drift to avoid).

## 4. Sublevels and shared entries

- **Sublevel (`entries/<name>/<context>/`):** records only what changes for that person (`at-work`, `casual`), seldom changing `identity = true` fields and overriding `expression`, `eyelids`, `mouth-state`, `gaze`, `head-yaw`, `attire`, `cosmetics` or `facial-hair` (keeping `headwear` untouched across outfit sublevels unless deliberate). Use `clear = [...]` when dropping a field set above (`clear = ["eyewear"]` or shaving bald).
- **Shared entry (`shared/<name>/`):** combined with any actor (`<actor> + tired`, `<actor> + outdoors`), setting only `identity = false` fields (`eyelids = "relaxed"`, `expression = "relaxed"`, `eyewear = "sunglasses"`). Never put `identity = true` list fields like `facial-lines` in a shared entry, because combining replaces the whole field; and do not set `headwear` in shared entries when actors carry permanent headwear (hijab, turban, kippah). Describe temporary fatigue signs in `words.md`.

## 5. Mixing

Mixing several faces (`"like Ada and Berta, a bit like Claudia"`, or `"Ada, but warmer"`) creates a new independent entry (`from` records what came from whom; later changes to Ada do not change it). Because averaging features pulls toward a familiar population prototype without unusual traits, a mix must protect or invent its own `signature`.

| Mix behaviour | Fields | Rule |
|---|---|---|
| **Can lie in between** | `age`, `presentation`, `skin-tone`, `skin-undertone`, `face-shape`, `proportions`, `build`, `eyebrows`, `nose`, `lips`, `cheekbones`, `jawline`, continuous `chin` contour/projection, `hair-colour`, `hair-texture`, `facial-lines` density | Interpolate weights; drop conflicting extremes (never combine `close-set-eyes` and `wide-set-eyes`) |
| **Must be taken whole from one** | `eye-colour`, `eye-shape` lid fold (`monolid` vs creased), `hairline`, `hair-style`, `facial-hair`, `skin-texture` (`smooth`/`weathered` base grain; discrete `freckled`/`blemished`), `chin = ["cleft"]`, `distinguishing-marks`, `cosmetics`, `expression`, `eyelids`, `mouth-state`, `gaze`, `head-yaw`, `eyewear`, `headwear`, `attire` | Never half-blend a scar, a chin cleft, a lid fold, freckles, a haircut, glasses, headwear or a pose: take one whole or omit it (contour/tilt inside `eye-shape` and zones inside `facial-hair` may combine without halving) |
| **Must be authored anew** | `character`, `signature`, `never` | Pick one clear deviation from the blended baseline as the new `signature`, re-rank `character` and review `never` |

- **What usually goes wrong:** (1) *prototype drift* — blending three faces cancels sharp bone angles and spacing quirks into a generic face; (2) *incompatible geometry* — combining contradictory hairlines, lid folds or spacing tags; (3) *orphan marks* — carrying half a scar or leaving `signature` unchanged from one parent.
- **How `"warmer"` moves fields:** shifts `character` toward `"warm"` / `"approachable"`; nudges `skin-undertone` toward `"warm"`; moves `expression` from `"neutral"` toward `"relaxed"` or `"happy"`; softens `eyelids` from `"squinting"` toward `"open"` or `"relaxed"`; shifts `mouth-state` from `"closed"` toward `"smiling-closed"` or `"parted"`; warms `hair-colour` and `attire` tones (lighting warmth stays in `cdsi`).

## 6. Together with others

A virtual actor is a style pairing `cdsf` with `cdsv`, `cdst`, `cdsm`, `cdsh` and `cdsi`.

| Neighbour | Must agree | May contrast on purpose |
|---|---|---|
| **Voices (`cdsv`)** | Actor `age` with vocal `age`; `presentation` with vocal `gender` unless intentionally cast; `expression` with `mood`, `pitch-range` and `effort` | `presentation` vs vocal `gender`, or composed `expression` with dry/playful `mood` and narrow `pitch-range` for deadpan comedy |
| **Tone (`cdst`)** | `character` and `expression` with `formality`, `warmth` and `respect` | Stern or weathered face delivering `warm` or `enthusiastic` prose, or composed face with `irreverent` lines |
| **Motion (`cdsm`)** | `character` with `stillness` and `camera-pace` (composed actors need measured pacing) | Still face across rapid `cut-rhythm` for comic timing |
| **Humour (`cdsh`)** | `persona` with `expression` (`straight-man` stays composed; `tease` stays alert), `signal` and `never` taboos | Calm, deadpan `expression` delivering `pointed` or `biting` jokes |
| **Images (`cdsi`)** | `cdsi` `stylisation`/`medium` with `skin-texture` realism; `gaze`/`head-yaw` with `shot-size`/`camera-angle` | `attire` hues contrasting with `cdsi` `background` or `palette` |
| **Brand (`cdsb`)** | `never` with brand vetoes; `attire` when wearing brand colours directly | Personal `skin-tone`, `hair-colour` and everyday `attire` outside brand accent hues |
| **Stories (`cdss`)** | Face traits and `age` align with `characters`, and `never` holds | Composed face against intense or `bittersweet` conflict |
| **Keynotes (`cdsk`)** | When `cast` is virtual, presenter face traits, `age`, and `gaze` align with `speaker-place`, `framing`, and `voice` | Calm composed face framing dramatic stage stings |

## 7. Sample entry (invented)

This sample (`sample`) is invented to show the shape; real entries live in `entries/` and start as trials in `cdse`.

`entries/sample/entry.toml`:
```toml
contract = 1
about = "Calm software explainer in her mid-thirties."
state = "draft"

[fields]
character = ["calm", "attentive", "unhurried"]
signature = "wide-set green eyes and a small mole beneath the left cheekbone"
never = ["never exaggerated or theatrical", "never sunglasses"]
age = 35
presentation = "feminine"
skin-tone = "light-medium"
skin-undertone = "warm"
face-shape = "oval"
proportions = ["wide-set-eyes"]
eye-colour = "green"
hairline = "rounded"
hair-colour = "dark-brown"
hair-texture = "wavy"
hair-style = "shoulder-length bob, parted on the left"
eyebrows = "medium thickness, soft natural arch"
distinguishing-marks = ["small mole beneath left cheekbone"]
expression = "relaxed"
gaze = "camera"
head-yaw = "slight-right"
eyewear = "thin-frame"
attire = "charcoal crew-neck knit"
```

`entries/sample/words.md`:
```markdown
Approachable and alert without looking rehearsed. Silver strands appear subtly near the left temple. Keep the smile small and unhurried.
```

`entries/sample/examples/neutral-front/example.toml`:
```toml
contract = 1
shows = ["face-shape", "proportions", "eye-colour", "nose", "jawline", "chin"]
like = true
note = "Shows face outline, eye spacing, iris colour, nose bridge, jawline and chin. Ignore the eyewear, plain grey background and shirt."
```

## 8. This form follows ...

- **FISWG Morphological Feature List & Physical Stability (v2.0):** anatomical fields (`skin-undertone`, `face-shape`, `proportions`, `build`, `eye-shape`, `eyebrows`, `nose`, `lips`, `cheekbones`, `jawline`, `chin`, `hairline`, `facial-hair`, `skin-texture`, `facial-lines`, `distinguishing-marks`) and adult `identity = true` stability.
- **CelebA (Wu et al., `arXiv:2210.07356`) & CelebAMask-HQ:** facial hair zones (`stubble`, `moustache`, `goatee`, `sideburns`), `build` (`Chubby`, `Double Chin`), `bangs`, `cosmetics`, `eyewear`, `headwear` and neck/ear accessories (`attire`).
- **Monk Skin Tone Scale (`arXiv:2305.09073`) & MakeHuman (`human.py`):** visual `skin-tone` bands, `age` in years, `presentation`, `build` muscle/body proportions and continuous vs discrete mixing rules.
- **VRM 1.0 (`expressions.md`), W3C EmotionML Vocabularies, FACS Cheat Sheet & GOV.UK Passport Photo rules:** `expression`, separate `eyelids`/`mouth-state`, `eyewear`, `headwear` and neutral camera `gaze`.
- **Face perception & Caricature (Wikipedia) + Model sheet (Wikipedia):** configural spacing (`proportions`), norm-deviation `signature`, and rotation angles (`head-yaw`).
- **MediaPipe Face Landmarker (`face_landmarker`, `face_landmarker.py`) & LivePortrait (`inference_config.py`):** `check = "code"` targets (`eyelids`, `mouth-state`, `gaze`, `head-yaw`) and separate animation regions.
- **Official prompting guides (Black Forest Labs FLUX guides, `Last-Modified` 2026-12-27; OpenAI `GPT-Image-2.6` image prompting guide, `Last-Modified` 2026-12-26; Google AI Studio Nano Banana guide, retrieved 2026-12-28):** reference-image consistency, verbatim identity traits, `build` / body shape preservation, concrete visible details and positive-first defaults for `never`.
- **Where it departs and why:** drops CelebA's subjective `Attractive` and image-defect `Blurry`, replaces binary geometry tags (`Oval Face`, `High Cheekbones`, `Pointy Nose` — low annotator consistency in Wu et al.) with multi-value `choices` plus `examples/`, uses plain lightness names plus `skin-undertone` instead of Fitzpatrick UV-burn or `MST-1`..`MST-10` codes, uses camera-relative `gaze` instead of VRM head-bone `lookAt`, separates permanent piercings (`distinguishing-marks`) from removable jewellery (`attire`), and keeps `headwear` separate from `attire` while leaving light/medium (`cdsi`) and voice (`cdsv`) to neighbours.
