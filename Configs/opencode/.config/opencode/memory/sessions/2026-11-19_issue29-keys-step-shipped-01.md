# Issue #29 — keys step shipped

**Date**: 2026-11-19
**Checkpoint**: 01
**Context**: auto
**Project**: /home/othman/work/desktop/pass-gui

Implemented and shipped pass-gui #29 (onboarding Keys step). Files: client/src/services/gpg.ts (pure command builders createKeyCommand/importFileCommand/importTextCommand + runKeyCommand via Neu.spawn; passphrase/armored key on stdin only, masked display), new client/src/components/onboarding/KeysStep.vue (inline Zod, create + file/paste import, shared StreamBox, new-key summary, Re-check, auto readiness.evaluate), client/src/pages/onboarding.vue (dispatch). Kept default keyring (no GNUPGHOME override); no readiness/.gpg-id/config changes. Senior-reviewer found F1 reentrancy race and F2 hardcoded exit code; both fixed and re-reviewed clean (zero findings). Verified mask format, mask typecheck (vue-tsc), git diff --check. Committed aa9603b and pushed to origin/main; issue auto-closed via 'closes #29' footer and verification comment posted. A concurrent sibling edit to Dockerfile (pnpm pin) was deliberately excluded from the commit and remains unstaged. No test runner exists; GUI walkthrough not executed.
