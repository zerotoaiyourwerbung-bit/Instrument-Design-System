# Button

Keys are buttons that physically travel: a 3px edge sits under each key and disappears when pressed.

**Variants:** `ins-key--signal` (one primary action per area, orange with `signal-ink` text), default (secondary, panel finish with `rule-strong` edge), `ins-key--ghost` (low-emphasis text action, underlined), `ins-key--danger` (destructive, `danger` text). **Sizes:** `--sm` 36px, default 44px, `--lg` 52px, `--round` for icon-only keys (needs `aria-label`).

**States:** hover brightens 3%; `:active` / `.is-pressed` drops 3px (`dur-press`, `ease-settle`); `.is-loading` hides the label and sweeps a bar (set `aria-busy="true"`); `[disabled]` 45% opacity.

**Rules:** never white text on signal. Max one signal key per panel. Icon + label is preferred over icon-only.
