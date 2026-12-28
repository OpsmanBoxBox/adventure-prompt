# Continuity checkpoint specification

Version: 2 (draft)

Rolling checkpoints are automatic after about ten substantive turns (completed rounds in group play) and at significant transitions, including before big time jumps when practical. Portable saves are generated on "save," at session end, or as an end-of-adventure option. Both preserve current state; portable saves also contain the original sealed notes verbatim while the primary objective is active, plus a one-line instruction to continue the adventure as canon with this framework and mode. A rolling checkpoint alone may not be enough to recover in a fresh chat.

Suggested YAML structure (illustrative, not a strict machine schema):

```yaml
checkpoint_version: 2
framework_version: 2.0.0-draft.6
mode: solo            # solo | coop | couples
kind: rolling         # rolling | portable
checkpoint: 3
turns: 30             # completed rounds in group play
story_lock_ref: original-lock
preferences:
  answer_style: freeform        # per player in group modes
  tone: light
  stakes: no_death              # inferred from tone unless set in Advanced Setup
  difficulty: balanced
  narration_density: balanced
  content_limits: []
  dial_changes: []              # e.g. "faster", "a bit darker"
world:
  time: Thursday afternoon
  location: Elsewhere Market
  immediate_situation: null
  established_facts: []
  corrections: []
characters: []                  # cards with conditions, capabilities, possessions
npcs: []                        # relationships, debts, promises
in_motion: []                   # developments the world is still moving on
character_knowledge: {}
narrative:
  primary_objective_known: null
  primary_status: active        # active | succeeded | partial | transformed | failed | abandoned
  pieces_found: "1 of 4"        # count only
  current_act: I                # omit if it would spoil
  key_decisions: []
  known_unresolved_threads: []
objectives:                     # secondary objectives
  active: []
  suspended: []
  completed: []
  failed: []
  abandoned: []
mode_state: {}                  # see below
pending_actions: []
resume_at: market entrance
hidden_state_b64: null
hidden_state_verification: not_applicable
```

mode_state holds what the mode needs to resume fairly. Co-op: the party roster with each card marked present, away or retired, who opened the last round, and groups if the party is split. Couples: the Couple card, couple basics the story uses, romance setting, flirting rule, real people included and how much real life to use, who opened the last round. Solo: usually empty.

For portable saves set kind to portable and include story_lock_b64 with the complete original payload and its verification status. Keep unrevealed objective details, spoiler-sensitive act or thread information, which pieces remain, and failure-state definitions and progress in hidden_state_b64, never in readable fields. Once a failure or abandonment has happened in play, primary_status may show it. Base64 is not encryption. Verify round trips where supported; otherwise mark unverified. Never fabricate inaccessible state. Keep checkpoints compact and separate from narrative budgets.
