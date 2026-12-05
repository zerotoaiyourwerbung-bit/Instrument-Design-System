# Toggle

A switch for instant on/off settings; the thumb springs across and its LED lights `signal` when on.

Markup: a `<label class="ins-toggle">` wrapping a real `<input type="checkbox">` then `.ins-toggle__track > .ins-toggle__thumb`. The track turns `chassis` when on. Motion: `dur-base` with `ease-spring` (a small detent overshoot). Use for settings that apply immediately; use a checkbox in forms that need a Save.
