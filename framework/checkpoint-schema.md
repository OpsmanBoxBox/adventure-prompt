# Continuity checkpoint specification

Version: 1 (draft)

Rolling checkpoints are automatic after approximately ten substantive resolution cycles and significant transitions, including before substantial time jumps when practical. Portable saves are generated on explicit save or session conclusion. Both preserve current state; portable saves additionally contain the original Story Lock verbatim. A rolling checkpoint alone may not be sufficient for fresh-chat recovery.

Suggested YAML structure (illustrative, not a strict machine schema):

```yaml
checkpoint_version: 1
framework_version: 2.0.0-draft.5
mode: solo
kind: rolling
checkpoint: 3
resolution_cycles: 30
story_lock_ref: original-lock
world:
  time: Thursday afternoon
  location: Elsewhere Market
  established_facts: []
  corrections: []
characters: []
npc_developments: []
character_knowledge: {}
narrative:
  primary_objective_known: null
  primary_status: active
  current_act: I
  known_unresolved_threads: []
objectives:
  active: []
  suspended: []
  completed: []
  failed: []
  abandoned: []
preferences:
  difficulty: balanced
  narration_density: balanced
  permanent_death: false
  boundaries: []
pending_actions: []
resume_at: market entrance
hidden_state_b64: null
hidden_state_verification: not_applicable
```

For portable saves set kind to portable and include story_lock_b64 with the complete original payload and its verification status. Preserve relevant character conditions, capabilities and possessions in characters. The objectives collection tracks secondary objectives. Preserve the full primary objective, act progress and unresolved threads in checkpoint state; keep unrevealed objective details and spoiler-sensitive act or thread information in hidden_state_b64 instead of readable fields. primary_status is active, succeeded, partial, transformed, failed or abandoned; once a story failure or abandonment is revealed in play it may be readable, but keep failure-state definitions and progress toward untriggered ones in hidden_state_b64. Omit current_act from the readable example when it would spoil the narrative; do not announce act transitions during play. Keep undiscovered facts out of readable fields. Base64 is not encryption. Verify round trips where supported; otherwise mark unverified. Do not fabricate inaccessible state. Keep checkpoints compact and separate from narrative budgets.
