# Instrument

Interfaces that feel like well-made hardware: keys that travel, LEDs that light, readouts you can glance at. Built for CRMs, AI agents, chat apps and admin backends.

Instrument is the house style of the Folio component library. It sits between flat SaaS minimalism and loud neobrutalism: warm grey surfaces, one signal orange, mono labels and dot-matrix numbers. Every control looks like something you could press.

## Principles

1. **One signal.** Orange (`signal`) marks the single most important thing in an area: the primary key, a lit LED, the send button. If everything is orange, nothing is.
2. **Controls are objects.** Keys have an edge and travel 3px when pressed. Wells (inputs, prompt) are pressed into the surface. Panels have a top highlight.
3. **Glanceable numbers.** KPIs use the dot-matrix `readout` face, always tabular, always in Indian grouping (₹4,80,000, ₹38.4L).
4. **Labels are channels.** Every value has a mono uppercase `label` above it, usually led by an LED dot whose colour means something.
5. **Text never loses.** No glass, no glow behind text. Every text pair passes 4.5:1 in all four themes.

## Finishes: Depth and Solid

Instrument has four themes: **Light · Depth**, **Light · Solid**, **Dark · Depth**, **Dark · Solid**.

- **Depth** adds subtle gradients (top to bottom on panels, keys, chassis and meter segments), a 1px top highlight on panels and keys, and soft drop shadows. This is the default.
- **Solid** is the review version: the same colours and layout, but every gradient collapses to a flat colour and shadows keep only the hard key edge.

How it works: components draw gradients from paired tokens such as `panel-top` and `panel-bottom`. In Solid themes both stops hold the same value, so no component code changes. See the **DepthVsSolid** card for all four side by side.

## Colour

| Role | Tokens | Rule |
|---|---|---|
| Ground | `bg`, `bg-top` | Page background, very slight top-down gradient in Depth |
| Surfaces | `panel`, `panel-top`, `panel-bottom`, `sunken` | Panels raise, wells sink |
| Hardware | `chassis`, `chassis-top`, `chassis-raised`, `chassis-ink`, `chassis-muted` | Dark strips: sidebar, user bubbles, the HOT badge |
| Text | `ink`, `ink-muted` | `ink-muted` is the lowest text contrast allowed (4.5:1+) |
| Lines | `rule`, `rule-strong` | Hairlines inside panels; key edges and dashed separators |
| Signal | `signal`, `signal-top`, `signal-bottom`, `signal-edge`, `signal-ink`, `signal-text`, `signal-halo` | Text on signal is always `signal-ink` (near-black), never white |
| Status | `ok`, `warn`, `danger`, `info`, `led-off` | Shown as LEDs plus words, never colour alone |

## Type

- **Archivo** (`sans`) for everything people read: titles 800, body 400, keys 600.
- **JetBrains Mono** (`mono`) for labels (11px, 0.14em tracking, uppercase), IDs, tool calls and numbers in tables.
- **Doto** (`dot`) for KPI readouts only: numbers, ₹, L and Cr. Never for words.
- **Mukta** (`deva`) for Hindi, with +10% line height for matras. It is in every family stack, so Hinglish and Hindi render in the same rhythm.

## Shape and space

4px grid (`space-*`). Keys and inputs use `radius-md` (10px), stat panels `radius-lg` (14px), feature panels and chat `radius-xl` (16px), LEDs and knobs `radius-round`. Feature panels may carry two screws in the top corners: decoration only, used once per screen.

## Motion

Motion is mechanical and short. Six signature moves, all in the **MotionLab** card:

| Move | Where | Timing |
|---|---|---|
| Key travel | Every key | `dur-press` 80ms, `ease-settle` |
| Meter fill | Meters, progress | 70ms stagger, slight overshoot |
| Readout count | Stat values on first view | `dur-count` 900ms, ease-out with a flicker |
| AI scan | Thinking well | 1.4s signal glow sweep |
| Tool done | Tool calls | amber blink, then a tick drawn in `dur-base` |
| Live LED | Badges, mic, agents | pulse = live, chase = working |

Toggles and knobs use `ease-spring` for a small detent overshoot. Toasts print out of a slot with `ease-mech` (stepped). Everything stops under `prefers-reduced-motion`.

## Iconography

Line icons at 1.8 to 2.4px stroke, round caps, `currentColor`, 16/18/20px. Icons sit inside keys or next to labels; status is shown with LEDs, not icons.

## Voice

Short, specific, in the user's language. Buttons are verbs (New deal, Book demo). Labels are nouns (PIPELINE VALUE). For Indian products, Hinglish placeholders are fine (`Kuch bhi poochho…`) and AI answers can be in Hindi.

## Using it

Load `tokens.css` and `components/bundle.css`, wrap the app in `.ins-root`, then use the classes: `ins-key` (+ `--signal`, `--ghost`, `--danger`, `--sm`, `--lg`, `--round`), `ins-panel`, `ins-stat`, `ins-readout`, `ins-label`, `ins-led` (+ `--on`, `--ok`, `--warn`, `--danger`, `--ring`, `--blink`, `--pulse`), `ins-meter`, `ins-badge`, `ins-toggle`, `ins-seg`, `ins-field` / `ins-input`, `ins-knob`, `ins-nav`, `ins-table`, `ins-chat`, `ins-tool`, `ins-prompt`, `ins-toast`, `ins-sweep`, `ins-chase`. Set `data-theme` to `depth`, `solid`, `dark` or `dark-solid` on any element to switch finish for that subtree.

## Saved alternatives

Three other directions were explored and kept for later on the "Folio Moods Preview" canvas, on its "Alternatives" page: Bento Pop (colour blocks, playful), Swiss Editorial (type and rules) and Midnight Matte (dark, tactile).
