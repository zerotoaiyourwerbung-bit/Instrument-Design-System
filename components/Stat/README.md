# Stat

Stat panels show one KPI as a dot-matrix readout that counts up when it appears.

Structure: `.ins-label` with an LED (colour = meaning), `.ins-readout` value, `.ins-hint` comparison. Count-up runs `dur-count` (900ms, ease-out cubic) with a short flicker; reduced motion shows the final value. Use Indian number grouping (`toLocaleString('en-IN')`) and ₹ L/Cr short forms.
