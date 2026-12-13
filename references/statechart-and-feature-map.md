# Statechart & Feature Map Templates

Below is an example contract for draft saving. Replace with the actual product behavior; list unconfirmed branches separately.

## Statechart

```mermaid
flowchart TD
    Editing -->|Click Save| Saving
    Saving -->|Click Again| Saving
    Saving -->|Write Confirmed| Saved
    Saving -->|Explicitly Rejected| DraftPreserved
    Saving -->|Connection Lost| OutcomePending
    OutcomePending -->|Reconnect Finds This Content| Saved
    OutcomePending -->|Confirmed Not Written| DraftPreserved
    OutcomePending -->|Still Unverifiable| PromptCheckLater
    PromptCheckLater -->|Re-query| OutcomePending
    DraftPreserved -->|Edit & Retry| Saving
    Saved -->|Continue Editing| Editing
```

Guardrails & Counterexamples (11 arrows, 3 invariants):

1. A single save creates at most one new version. Click rapidly and inspect the version list.
2. Never show "Saved" before verification. Drop the receipt, recover, and check the status message.
3. Rejected saves preserve the draft. Force a write failure and verify the input character by character.

Pending confirmation: Can the user keep editing while `OutcomePending`? If yes, how is new content distinguished from the stale receipt?
Once confirmed, keep one repeatable acceptance step per invariant.

## Feature Card

Copy the Markdown block below. Examples show expectations; replace with real evidence.

```markdown
# Save Draft
Scope: Single user editing one draft
Status: Pending verification
Basis: Spec version & last verification date

## Sub-features
- Manual save while editing
- Prevent duplicate submission while saving
- Verify outcome after disconnect recovery
- Preserve draft after save rejection
- Excludes multi-user collaborative merge

## User POV
- I type text in the editor.
- I click Save and see it is processing.
- I click again and only one save is processed.
- When offline, I am told the outcome is not yet confirmed.
- After reconnecting, I can check whether the save landed.
- On failure, I can still copy my original draft.
- On success, reopening the draft shows the exact same content.

## Proof bar
- Record pre-save version count on an isolated account.
- Input text with newlines, save, reopen, and verify character by character.
- Double-click rapidly; version count increases by 1 only.
- Drop receipt after write; recover and verify original version.
- Simulate explicit rejection; verify input and version count stay unchanged.
- Evidence location: test path, result, and date.

## Gotchas
- Do not treat unknown outcome as confirmed failure.
- Late receipts must not overwrite subsequent edits.
- Empty-draft save rule pending confirmation.
- Offline editing behavior pending confirmation.
```
