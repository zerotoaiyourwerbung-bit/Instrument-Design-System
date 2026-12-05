# Meter

A segmented LED meter shows progress or probability in 8 to 10 discrete steps.

Lit segments use the signal gradient; unlit use `led-off`. On first view the segments light one by one (70ms stagger, slight overshoot). Give it `role="meter"` with values, and always show the number in text next to it.
