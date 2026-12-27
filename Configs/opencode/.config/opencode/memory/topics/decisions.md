# Decisions

- id: decisions-001
  date: 2026-11-14
  tags: [cerulean,pr-33,cli,exit-codes]
  project: cerulean
  fact: cerulean PR #33 (stdin no-FS-walk + unreadable dirs): maintainer efredriksson wants walk errors collected, printed to stderr, and non-zero exit — never silently skipped; stdin mode must not touch the filesystem at all (Ahmeds narrow scope). Chosen semantics mirror process_files: process readable files, print all discovery errors to stderr, exit 1. Tests use shared helpers.locked_tree() + busted finally.

- id: decisions-002
  date: 2026-11-14
  tags: [commit-sage, logo, branding, design]
  project: commit-sage
  fact: commit-sage logo direction chosen by user: attempt-5 from Nano Banana generations — hooded sage face, closed eyes, amber spark third eye, beard rendered as a git graph; dark lockup with lowercase 'commit-sage' wordmark. Files live in /tmp/opencode/attempt-*.jpg (transient).

- id: decisions-003
  date: 2026-11-16
  tags: [vitepress,astro,migration,obsidian,notes-site]
  project: obsidian
  fact: Repo is an Obsidian vault published via VitePress 2.0.0-alpha (srcDir=src, 419 md files, ~53s build); 2026-11-16: user ACCEPTED the stay-on-VitePress + Vue-in-Markdown route (rejected Astro/Hugo/SPA for now); report at /tmp/opencode/markdown-vs-framework-migration-report.md (post-publication corrections appended); @vercel/speed-insights removed; user staged srcExclude fix themselves.

- id: decisions-004
  date: 2026-11-16
  tags: [vitepress,callouts,gfm-alerts]
  project: obsidian
  fact: VitePress renders Obsidian `> [!note]`-style callouts natively as GFM alerts (dist output: <div class="warning custom-block github-alert">); no plugin needed — an earlier claim in the migration report that they render as raw blockquotes was wrong and retracted 2026-11-16.

- id: decisions-006
  date: 2026-11-16
  tags: [pipelineviz,summarize-material,phase1]
  project: obsidian
  fact: 2026-11-16 (later): user found PipelineViz 'just a fancy table'; redesigned into interactive k+n-1 vs k+2n-1 simulator (n slider 1-12, slow-stage picker, discrete-event sim, bubbles rendered); Lecture-5 updated to <PipelineViz :initial-n=10>. summarize-material SKILL.md weaknesses 1,3,5,6,7 fixed (mandatory 4-check verification pass incl. exam probe, toolchain/-layout/RTL notes, vault frontmatter rule, worked example); weaknesses 2 (readtime fragility) and 4 (unslop dep) deliberately left. Build green 61s.

- id: decisions-005
  date: 2026-11-16
  tags: [viz,skill,policy]
  project: obsidian
  fact: Phase 1 visualizer work done 2026-11-16: @viz alias + SSR-safe Stepper/PipelineViz in .vitepress/theme/components/viz/; pilots in YearThree/FirstTerm; AGENTS.md pattern docs; cytoscape + @vercel/speed-insights removed; build green. Viz policy relaxed same day: NO per-note cap, NO whitelist — add visualizers freely if they add value; components live only in .vitepress/theme/components/viz/ (@viz namespace); markdown carries only wiring (script setup import + tag), never component code.

- id: decisions-007
  date: 2026-11-16
  tags: [readtime,skill,tolerance]
  fact: readtime cannot exclude Vue wiring (script setup + tags count as words). summarize-material rule 2026-11-16: notes with component blocks may exceed source read time by up to 10%; measure prose with wiring stripped for precision; zero tolerance otherwise.

- id: decisions-008
  date: 2026-11-16
  tags: [course-work, computer-graphics, figures]
  project: obsidian
  fact: ComputerGraphics assignment figures: drawing grid must be locked to 1 unit = 1 cm = 2 grid cells and 1 cell = 0.5 cm; no cell-size slider; proportions map to paper for hand-copying.

- id: decisions-009
  date: 2026-11-19
  tags: [onboarding,issue-26,config,ask-first,ensure]
  project: pass-gui
  fact: #26 (missing-config step): Config.ensure() becomes directory-only; Config.load() returns in-memory defaults when no file; Config.createDefault() is the only explicit creator; imports validate schema then write raw TOML verbatim; useConfigStatus composable owns real ConfigStatus. Ask-first is non-negotiable; no silent overwrite.

- id: decisions-010
  date: 2026-11-19
  tags: [onboarding,issue-27,config-validator,gnupg-home,warnings]
  project: pass-gui
  fact: #27: dedicated ConfigValidator service owns all config validation (composes Zod schema + content checks); per-store gnupg_home only (no global one exists); active store invalid -> blocking error, inactive store invalid -> warning; useConfigStatus returns status/errors/warnings; read-only error UI, editor stays #28. Standing review gate temporarily delegated to a clean senior-reviewer for this ticket.

- id: decisions-011
  date: 2026-11-19
  tags: [onboarding,issue-28,config-editor,editor-allowlist,debounce]
  project: pass-gui
  fact: #28: ConfigValidator.validateText + Config.replaceText write raw TOML verbatim; Save only when valid and dirty; $EDITOR honored only for a conservative GUI-editor allowlist (flags ignored), else system association via new Neu.openPath; file manager opens parent dir; refDebounced 300ms; delegate commit/push/close to zero-findings senior-reviewer (as #27).

- id: decisions-012
  date: 2026-11-19
  tags: [askpass,security,issue-45,in-app-prompt]
  project: pass-gui
  fact: pass-gui askpass policy: system helpers only (Linux zenity/kdialog/yad/ssh-askpass/x11-ssh-askpass; macOS osascript/ssh-askpass). No in-app password prompt, env-var bridge, temp secret file or FIFO — user rejected as a security risk. #45 hides Run for me when no helper exists.

- id: decisions-013
  date: 2026-11-19
  tags: [onboarding,issue-29,gpg-keys,passphrase,stream-box]
  project: pass-gui
  fact: #29: Gpg service gains createKey/importKey via Neu.spawn; quick-generate-key with default default <expiry>, passphrase via stdin only and [passphrase hidden] in display; picker + armored paste import; inline Zod form schema; default keyring only; auto recheck; no .gpg-id (that is #30). Human review required (review delegation was only #27/#28).

- id: decisions-014
  date: 2026-11-19
  tags: [pass-gui, issue-29, gpg, onboarding, keys-step]
  project: pass-gui
  fact: #29: GpgService exposes pure command builders (createKeyCommand/importFileCommand/importTextCommand) returning {args, stdin, display} plus runKeyCommand via Neu.spawn; passphrase/key material stays in stdin only, display built with buildDisplayCommand + SECRET_MASK. KeysStep is a single onboarding component (inline Zod, shared StreamBox run state). Awaiting human review — no commit/close.

- id: decisions-015
  date: 2026-11-19
  tags: [pass-gui, issue-29, review-gate, authorization, shipped]
  project: pass-gui
  fact: For #29 the user explicitly re-authorized (2026-11-20) a zero-findings senior-reviewer delegation; exercised after two review rounds (F1 reentrancy lock, F2 real GPG exit code), committed as aa9603b, pushed and issue auto-closed by the 'closes #29' footer. Other tickets still need explicit human approval.

- id: decisions-016
  date: 2026-11-20
  tags: [rustow,root-targeting,ux,config,trailing-slash]
  project: rustow
  fact: rustow root mapping kind must come from the source path's actual filesystem type (dir vs file), never from a trailing slash in config keys/values; slashes are cosmetic and normalized. ADR 0001 amended 2026-11-20 accordingly.

- id: decisions-017
  date: 2026-11-20
  tags: [rustow,v0.2.0,review,authorization,push]
  project: rustow
  fact: For rustow v0.2.0 execution, the user authorized commit + push + issue-close without further confirmation once the senior-review verdict is clean (2026-11-20). Note: repo has no open GitHub issues to close; branch v0.2.0 was pushed, PR creation left to the operator.

- id: decisions-018
  date: 2026-11-20
  tags: [rustow,releases,tags,release-please,convention]
  project: rustow
  fact: rustow release tags must be plain vX.Y.Z (no component prefix). Config uses include-v-in-tag=true + include-component-in-tag=false; alias tags v0.1.3/v0.1.4/v0.2.0 were pushed pointing at the same commits as rustow-v* tags so release-please can find the previous release.

- id: decisions-019
  date: 2026-11-21
  tags: [onboarding,issue-21,meta-issue,subagent-driven-development,review-gate]
  project: pass-gui
  fact: Onboarding epic: finish #30/#31/#32 using subagent-driven-development (fresh implementer + spec/quality task review + fix loops + final whole-branch review). #21 meta issue stays OPEN until the user explicitly says to close it. For #30-32 no commit/push/close without human approval (delegation was only #27/#28); adapt SDD so implementers do not commit.

- id: decisions-onboarding-revisit-flag
  date: 2026-11-21
  tags: [onboarding, settings, revisit, redirect, done-step]
  project: onboarding-final-tasks
  fact: pass-gui onboarding re-entry (task #32): Settings 'Run setup again' → /onboarding?revisit=1; reverse redirect in onboarding.vue skips when route.query.revisit present; Done step has 'Enter app' button → router.replace('/'). Query-flag mechanism chosen over in-app state flag: stateless, smallest change; normal completion (no flag) unchanged.

- id: decisions-020
  date: 2026-11-21
  tags: [pass-gui, onboarding, review, store-step]
  fact: Pass GUI whole-branch review done (base 12e6c8a, detached HEAD): Ready to merge — #30 (StoreStep.vue + store-repair.ts) and #31 (StoreStep extension) and #32 (onboarding.vue/settings.vue) all meet their briefs, cited by file:line; mask typecheck exit 0 (re-run by reviewer). Settings 'Run setup again' → /onboarding?revisit=1; reverse redirect skips on ?revisit=1; Done step offers Enter app (onboarding.vue:228-237, 160-162). Carried minors triaged DEFER: M30.1 contextually inapplicable; M30.2 brief permits stderr in <pre>; M30.3 buttons unreachable when storePath null + handlers no-op; M30.4 keyLabel duplication brief-sanctioned; M31.1 detection omits getGpgHome (needs path-matched fix); M31.2 banner 'repairs' vs glossary 'Remediation action'; #32 link adjudicated. New minor: STORE_SCAN_FAILED has no Store-step remediation UI (subtitle reads 'no blocking issues').

- id: decisions-021
  date: 2026-11-21
  tags: [pass-gui,onboarding,store-step,revisit,store-repair,merge]
  project: pass-gui
  fact: pass-gui onboarding final tasks (#30/#31/#32): unknown-recipient replacement key uses a Gpg.listSecretKeys() Select picker; 'Run setup again' uses /onboarding?revisit=1 with reverse-redirect skip and Done-step 'Enter app'. All reviews clean. Merged locally to main (fast-forward) on user approval; original session then amended the merge to include its neutralino.config.json change, so main is now d909054 (worktree branch onboarding-final-tasks still at 5809195). NOT pushed; #21/#30/#31/#32 remain OPEN. Session moved back to original repo main checkout.

- id: decisions-022
  date: 2026-11-26
  tags: [browser, sync, git, rust, tauri, report]
  project: test
  fact: User is evaluating a personal Rust/Tauri tool to sync browser profile data via Git; feasibility report written at docs/browser-profile-git-sync-feasibility.md (verdict: desktop-only snapshot/merge feasible, stock mobile and credential sync are hard blockers).

- id: decisions-023
  date: 2026-12-01
  tags: [android,external-player,package-visibility,queries]
  project: nuviomobile-enhanced
  fact: NuvioMobile-Enhanced: external player detection needs explicit <queries><package> entries in androidApp/src/main/AndroidManifest.xml (Android 11+ package visibility); without them getPackageInfo() filters out installed players like NextPlayer (dev.anilbeesetti.nextplayer) and the picker shows only Android System.

- id: decisions-024
  date: 2026-12-03
  tags: [setup cross-reference conflicts dates qaderoon degree email]
  project: ai-job-search
  fact: Setup 2026-12-03 resolved document conflicts: LinkedIn project dates (2022, based on repo creation dates) are wrong; CV dates (2024) are correct. Qaderoon role follows 2026-06-resume: Full-stack Developer (Volunteer), ended 04/2025, mostly frontend plus backend admin-dashboard work. Degree name is Information Communication Technology (ICT). Main email ahmad.ali.othman@outlook.com, an alias of original trollingosman101@outlook.com. shellScripts role deliberately excluded as low value.

- id: decisions-025
  date: 2026-12-10
  tags: [rustow,root,as-root,guardrail,ADR-0001]
  project: rustow
  fact: rustow v0.2.0+: running as root (EUID 0) requires --as-root as an explicit acknowledgement; without it the run aborts before dispatch even on a TTY. Non-root behavior unchanged (prompt for root-mapped steps, non-TTY hint, --as-root skips prompt). ADR 0001 amended 2026-12-10.

- id: decisions-026
  date: 2026-12-11
  tags: [pass-gui,entries,move,copy,no-clobber,F1,code-review]
  project: pass-gui
  fact: pass-gui F1 (2026-12-11 review): Entries.move/copy share assertDestinationAbsent() in client/src/services/entries.ts probing both <new>.gpg and bare <new> on disk before Pass.exec, returning EntriesWriteError kind 'exists'; RenameEntryDialog and MoveOrDuplicateDialog fast-fail via buildIndex(tree).byPath. Fix is in working tree uncommitted pending human review (mask format + typecheck pass; no tests exist and user forbade creating them).

- id: decisions-027
  date: 2026-12-11
  tags: [pass-gui,F2,pasteEntry,vm-verification,qemu]
  project: pass-gui
  fact: pass-gui F2 fixed 2026-12-12 (uncommitted at time of storing): pasteEntry builds store-relative dest by pure string join with segment validation; Fs.join doc warns absolute-bases-only. VM-verified end-to-end: pre-fix binary pasted into <store>/tmp/pass-gui-local/Folder/myentry.gpg, rebuilt binary (mask build --dev) pasted correctly to Folder/myentry.gpg. Key VM facts: Void VM zsh is default shell now (run ssh commands directly, no bash -c); launch app via ~/Public->/mnt/vmshare wrapper pattern with setsid + DISPLAY=:0 or ssh hangs; weakly_canonical absolutizes relative joins only when first segment exists under app CWD; work/forks/neutralino/cpp is a clone, fs.cpp byte-identical to vendored docs/external-resources copy.

- id: decisions-028
  date: 2026-12-17
  tags: [java-gui,SmartPaint,JavaFX,assignment2]
  project: java-gui
  fact: SmartPaint (Assignment II) source of truth is the official PDF at ~/Documents/Semester-1/Java Programming II/Assignments/Assignment 2/; Lecture 1's Swing/JDesktopPane spec is explicitly not valid, JavaFX Canvas + GraphicsContext is mandated.

- id: decisions-029
  date: 2026-12-27
  tags: [pass-gui-rs, tauri, migration, architecture]
  project: pass-gui-rs
  fact: pass-gui-rs migrates pass-gui from Neutralinojs to Tauri 2 via client/src/lib/tauri-bridge.ts compatibility layer over 21 Rust primitive commands; config path parity preserved (com.github.passgui, <config>/pass-gui/config.toml); tests deferred per user.
