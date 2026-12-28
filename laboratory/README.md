# Adventure Laboratory

Experimental prototype; not a replacement for the current Solo, Co-op or Couples prompts.

Copy the entire [standalone prompt](adventure-laboratory.md) into a fresh conversation. It contains the [shared core](../framework/shared-core.md) and [laboratory extension](laboratory-extension.md). The latter includes the Town of Elsewhere fixture. When editing either source, regenerate the standalone by concatenating the core, a Markdown horizontal rule, and the extension.

The prototype explores objective-led open-world storytelling, adaptive three-act structure, causal resolution, dynamic narrative budgets and [continuity checkpoints](../framework/checkpoint-schema.md). The storyteller generates one central objective with genre-dependent revelation and multiple feasible approaches. Secondary goals, diversions and explicit abandonment remain legitimate.

Version 0.2.0 / Shared Core 2.0.0-draft.3. The opening now includes a visible character card, neutral motivation and immediately actionable opportunities before the first decision. The laboratory intentionally bypasses interactive setup; production modes retain Quick Start and Advanced Setup.

Initial user-reported observations from ChatGPT, Gemini, Claude and Grok on draft.2: all displayed a Base64 Story Lock and introduced the world, but character orientation and actionable direction were insufficient. Draft.3 addresses these observations; the original transcripts and encoding validity have not been independently verified.

Version 0.3.0 / Shared Core 2.0.0-draft.4. User feedback on draft.3 indicated a more engaging opening but insufficient sustained narrative direction. Draft.4 restores one storyteller-generated primary objective, adaptive three acts, narrative momentum, genre-dependent revelation and brief significant NPC introductions. The setting remains fixed while the generated objective may vary. Checkpoints now preserve narrative state. The opening retains the character card and actionable opportunities.

Version 0.4.0 / Shared Core 2.0.0-draft.5. At user request, the Story Lock now includes three locked failure states for the primary objective: two story failures tied to independent forces, and one abandonment state for walking away or never taking part. Quiet play and diversions are not failures; abandonment by non-participation needs the central direction to be clear, a closing-window signal in the world, and the driving force reaching its locked outcome. Any conclusion, including failure, opens the end-of-adventure options: keep going, a new narrative arc, or a portable save.

Version 0.5.0 / Shared Core 2.0.0-draft.6. The core now carries the shared player-facing layer from the current Solo, Co-op and Couples prompts (speech and action marks, setup flow, dial, skip that, imagine, stuck help, story check, two-layer truth, required pieces, Story Lock status card), a mode override list and setup order per mode near the top, and American spelling. The fixture now states tone, length and answer style.

Status: revised prototype, awaiting retest. Exact character counts and Base64 encoding depend on available platform capabilities. Formal test definitions, results schemas, automation and cross-platform testing are deferred. Existing production prompts remain unchanged.
