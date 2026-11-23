# Issue #45 — askpass availability, cross-platform helpers, plain-sudo copy

**Date**: 2026-11-19
**Checkpoint**: 01
**Context**: auto
**Project**: /home/othman/work/desktop/pass-gui

Shipped #45 as commit a66e5f9, pushed to origin/main, issue auto-closed COMPLETED. Files: askpass.ts (side-effect-free isAvailable() probe; Linux chain zenity/kdialog/yad/ssh-askpass/x11-ssh-askpass; macOS osascript hidden-answer -> ssh-askpass; empty-string-aware DISPLAY/WAYLAND check; plainSudoCommand()). BinariesStep.vue (canRun gated on probe, persistent inline runError + Logger.error, helper-install note, StreamBox shows plain sudo). BinaryGuide.vue (display/copy plain sudo, emit keeps raw -A). guides.ts comment. neutralino.ts added quiet flag so commandExists misses don't log as errors, narrowed to exitCode===1 CommandFailedError. Senior reviewer took three rounds: F1 raw CommandFailedError.message leaked sudo -A/wrapper path into inline error; F2 which-miss log noise; F1-b ensure() error path leaked wrapper path; F2-b quiet masked all probe errors. All fixed, final review ZERO FINDINGS. mask typecheck passed. No test runner — manual Void/macOS VM walkthrough still needed. User explicitly authorized commit/push/close on clean review (recorded in core memory).
