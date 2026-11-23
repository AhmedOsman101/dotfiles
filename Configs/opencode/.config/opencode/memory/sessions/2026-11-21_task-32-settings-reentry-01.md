# Task #32: Settings re-entry, Done-step Enter app, static cold-start verification

**Date**: 2026-11-21
**Checkpoint**: 01
**Context**: 40% used at checkpoint
**Project**: onboarding-final-tasks

Task #32 (onboarding overhaul epic, #21): Settings has 'Run setup again' linking to /onboarding?revisit=1 (settings.vue header). onboarding.vue reverse redirect now skips when route.query.revisit is present; normal completion unchanged. Done step gains 'Enter app' → router.replace('/') so a deliberate revisit has no dead end. mask typecheck: exit 0 (vue-tsc --build). Cold-start + auto-skip verified by static walkthrough: StoreStep.vue advance paths (doInit → switchTo → readiness.evaluate, createGpgId, replaceRecipient) each end in readiness.evaluate → machine watch syncs selectedStepId; Keys skipped when keyring non-empty; currentStepId 'done' when READY/STORE_EMPTY; STORE_EMPTY non-blocking unchanged. step-machine.ts unchanged — no bug found. No GUI run (static per honesty rules).
