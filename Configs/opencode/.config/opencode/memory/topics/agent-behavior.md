# Agent Behavior

- id: review-gate-pass-gui
  date: 2026-11-19
  tags: [review-gate, pass-gui, commit, issue-45, delegation]
  core: true
  fact: In pass-gui, never commit or close an issue without explicit human review approval — present the diff first. Exceptions already exercised: #27, #28, and #45 (user authorized zero-findings senior-reviewer delegation; #45 was committed as a66e5f9, pushed and closed on 2026-11-19 after three review rounds). Any future ticket still requires explicit human approval unless the user grants it again.

- id: storestep-replacement-picker
  date: 2026-11-21
  tags: [pass-gui, onboarding, store-step, design-decisions]
  project: onboarding-final-tasks
  fact: pass-gui StoreStep (onboarding-final-tasks worktree): unknown-recipient replacement is chosen via a Select picker over Gpg.listSecretKeys() (AddStoreWizard pattern) — never config gpg.key or free text; StoreRepair.replaceRecipient writes the new keyId on line 1 of .gpg-id and keeps old non-blank non-comment lines as '# ' comments. pnpm not on PATH here; lives at /home/othman/.local/share/mise/installs/pnpm/12.21.0/.

- id: agent-behavior-001
  date: 2026-11-21
  tags: [onboarding,store-step,fix-first]
  project: onboarding-final-tasks
  fact: onboarding-final-tasks #31: StoreStep.vue extended with init/adopt offer (name + path + folder picker + Gpg.listSecretKeys picker, detection via StoreValidation.validate) + fix-first (Readiness.check probe of other stores -> READY/STORE_EMPTY; Switch to / Create new secondary)
