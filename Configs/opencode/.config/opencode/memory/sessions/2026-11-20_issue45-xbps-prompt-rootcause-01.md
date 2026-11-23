# Post-#45 runtime bug: interactive package manager aborted with exit 0

**Date**: 2026-11-20
**Checkpoint**: 01
**Context**: auto
**Project**: /home/othman/work/desktop/pass-gui

After #45 shipped, VM test showed zenity/sudo worked but install silently did nothing. Root cause proven from VM log: `Neu.spawn` closes stdin; xbps-install printed 'Do you want to continue? [Y/n]', got EOF, printed 'Aborting!' and exited 0, so the runner reported success and readiness stayed NEED_PASS. Fix: guides.ts made 37 prompting commands non-interactive (apt/dnf/yum/zypper -y, xbps-install -y, paru/yay --noconfirm). Also fixed a spawn event-listener race (listener now attached before os.spawnProcess, early events buffered) that caused fast-exiting children to hang with no logs. Temporary [a4f2] diagnostics added, used, then removed. mask typecheck passed; mask build --dev synced fresh binaries to ~/Public/pass-gui. User confirmed fix works; settings page shows pass 1.7.4, gpg 2.4.9, 1 secret key, active_store=default. Added XFCE autostart no-blank entry in VM. Changes remain UNCOMMITTED pending explicit user review (new ticket, #45 delegation does not cover it).
