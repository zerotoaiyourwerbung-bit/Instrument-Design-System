# Workflow canvas
Dotted recessed board with draggable `.ins-node` cards joined by bezier edges. Signal-tagged nodes are AI steps; the running node lights its output port and the live edge animates its dashes. This is a lightweight base: for production graphs with zoom, minimap and connection dragging, wrap React Flow and keep these classes as its node and edge renderers.
