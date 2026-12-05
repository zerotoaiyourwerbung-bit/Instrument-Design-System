# CrmApp

A complete, working CRM screen assembled only from Instrument components: the reference for how the pieces fit together.

**What it uses:** Sidebar (chassis nav with agent load Meter and auto-reply Toggle), Input (search, notes), Segmented (Board/Table view, Deal/Assistant/Agent tabs), Button keys (Import with loading state, New deal, Move stage, Mark won), Loader (WhatsApp sync sweep, agent LED chase), Stat readouts that re-count when deals move, a pipeline board of deal cards with Meters and Badges, DataTable view, DealCard detail with screws, a WON stamp, ChatThread with ToolCall rows, thinking scan and streaming Hindi answers, PromptInput, Knob for agent creativity, and Toasts that print out of a slot for every action.

**Try:** click any deal, press "Move to next stage" or "Mark won", add "+ New deal", switch to Table, search, add a note with Enter, open Assistant and ask "Summarise in Hindi", turn the creativity knob in Agent.

**Layout rules it demonstrates:** chassis sidebar 220px; one signal key per area (New deal in the header, Mark won in the deal panel, Send in chat); numbers always in `mono` or `readout`; board columns are recessed wells (`sunken` + `shadow-recess`) holding raised cards (`shadow-key`) so dragging feels like lifting a key out of a tray.
