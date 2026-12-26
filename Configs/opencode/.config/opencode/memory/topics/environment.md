# Environment

- id: environment-001
  date: 2026-11-14
  tags: [cerulean,install,luarocks,lua]
  project: cerulean
  fact: System Lua is 5.5 (/usr/bin/lua, lua5.5). ceru is installed via `sudo make rock` (luarocks dev-1) at /usr/bin/ceru + /usr/share/lua/5.5/cerulean; modules compiled from local dist/. Do NOT use plain `make install` — its default LUADIR=/usr/local/share/lua/5.4 mismatches system Lua 5.5, producing a duplicate/stale wrapper. To reinstall after source changes: make compile && sudo make rock. Uninstall with `sudo luarocks remove cerulean`.

- id: environment-002
  date: 2026-11-14
  tags: [rustow,name-collision,aur,gitlab,distribution]
  project: rustow
  fact: The name 'rustow' is taken by Erenoit/rustow on GitLab (gitlab.com/Erenoit/rustow), published on AUR as rustow-git (submitted 2022-10-21, GPL-3.0+, ~68 commits, v1.0 June 2024, last commit 2024-07-18). Independent same-name GNU Stow replacement in Rust; not a fork of this project. AUR lookup confirmed 2026-11-14. Constraint: this project cannot publish to AUR under 'rustow-git'. Project ships publish=false (no crates.io); GitHub repo is AhmedOsman101/Rustow (namespaced, no collision). Renaming the binary/crate would touch config dir, env vars, docs, hooks — heavy for zero functional gain.

- id: environment-003
  date: 2026-11-16
  tags: [pdfx, llamaparse, pdf extraction, summarize-material]
  fact: summarize-material skill (updated 2026-11): pdfx --llamaparse tier table — fast=1 credit/page (text-only), cost_effective=3 (text-heavy, NO images), agentic=10 (straightforward diagrams/images), agentic_plus=25 (complex layouts/diagrams). Image-heavy slide decks MUST use agentic or higher, never cost_effective; agentic-full undocumented — ask first. 20,000 credits/month budget; always estimate pages×tier before spending; per-page re-extract on failure, never re-dump whole file. Still: question-tool go-ahead or pre-authorization first ('use llamaparse' in the request); garbage-but-nonempty = ask. User corrected tier choice on 2026-11-16: cost_effective was wrong for Section-1.pdf (billed 3/page but images need agentic 10/page).

- id: environment-004
  date: 2026-11-18
  tags: [hardware, disks, lean11, windows11, kvm, vm]
  fact: othman's PC: Arch, i3-10105F 4c/8t, 16GB RAM, GTX 660 (Kepler, EOL nvidia 470 driver), /dev/kvm available. Disks: /dev/sda 120GB = Win10 (problematic), /dev/sdb 512GB btrfs = Arch root (~162G free; work dirs must go here, /tmp is tmpfs 7.8G), /dev/sdc 1TB NTFS = games. lean11 tool at ~/programs/lean11-0.1.1-linux-x86_64 (bin/lean11 v0.1.1); Win11 26H2 ISO build 26300.9457 in ~/Downloads/OSimages/.

- id: environment-005
  date: 2026-11-18
  tags: [virt-manager, win11-vm, spice, webdav, shared-folder]
  fact: virt-manager VM 'win11': q35/OVMF + Secure Boot, 4 vCPU, 8GB RAM, SATA disk /var/lib/libvirt/images/win11.qcow2, e1000e NIC, SPICE graphics, existing spicevmc channel com.redhat.spice.0, swtpm 2.0. Installed successfully from ~/Downloads/OSimages/lean11/lean11.iso (trimmed Win11 26H2, Defender+WU disabled, ~2GB RAM/125 processes). Folder sharing: add spicevmc channel org.spice-space.webdav.0 via 'virt-xml win11 --add-device --channel spicevmc,name=org.spice-space.webdav.0'; guest needs virtio-serial driver (virtio-win-0.1.240.iso) + spice-webdavd-x64-2.4.msi; host connects with 'spicy --spice-shared-dir=/home/othman/Public --uri=<virsh domdisplay win11>'. virt-viewer/remote-viewer not installed; spicy is.

- id: environment-006
  date: 2026-11-19
  tags: [pnpm, mask, path, pass-gui, typecheck, format]
  fact: In this agent shell PATH, `pnpm` is missing, so `mask typecheck`/`mask format` fail with `pnpm: command not found`. A working pnpm 12.14.0 binary exists at /home/othman/.local/share/pnpm/package-manager-store/v11/links/@/pnpm/12.14.0/a9c2e4d2f066285cbeab841072cb8c0c5e4bd148a2f983cd9062f6ec5b4ca487/bin — prepend that directory to PATH when invoking mask (do not run pnpm directly; AGENTS.md forbids it).

- id: environment-007
  date: 2026-11-19
  tags: [opencode,subagent,senior-review,agent-id]
  fact: In this OpenCode setup the subagent tool rejects agent ids `senior-review` and `senior_review` (error: 'Unknown agent'); the working id for the senior-review role is `senior-reviewer`.

- id: environment-008
  date: 2026-11-19
  tags: [neutralino fork,pnpm update,dependency version,pass-gui]
  project: pass-gui
  fact: pass-gui pins @neutralinojs/lib to the GitHub fork github:AhmedOsman101/neutralino.js#pnpm (see root package.json + pnpm-lock.yaml codeload tarball). The fork's package.json version is 6.9.0 — identical to stock npm 6.9.0 — so the version number alone cannot tell fork from npm; do not flag a fork->npm swap based on version alone. 'pnpm update' bumps many resolved versions in node_modules but package.json uses caret ranges, so the fork spec stays; if the lockfile is reverted, node_modules drift is local-only.

- id: environment-009
  date: 2026-11-20
  tags: [samba, virbr0, boot-order, cifs]
  fact: Host Samba share vm -> /home/othman/Public bound to virbr0+loopback. Gotcha: at boot smbd sometimes bound only to 127.0.0.1 (guest got CIFS error 111); fixed by restarting smb and adding systemd drop-in /etc/systemd/system/smb.service.d/10-after-libvirt.conf (Wants/After network-online.target libvirtd.service). Verify with ss -tlnp | grep 445. Void guest mounts via NM dispatcher 99-vm-share (verified visible in VM).

- id: environment-011
  date: 2026-11-20
  tags: [vm, voidlinux, pass-gui, test.sh, sudo, askpass, testing]
  fact: pass-gui VM testing caveat: ~/Public/pass-gui/test.sh runs `sudo mv /usr/bin/gpg /usr/bin/gpg.hidden` first, which caches the sudo timestamp for the user. Subsequent app `sudo -A` calls are then already authenticated and zenity never prompts, so it cannot be used to verify the askpass flow. Add `sudo -k` before launching the app for a faithful test. This cached timestamp also explains apparent 'no password prompt' reports — do not misdiagnose it as an app defect.

- id: environment-014
  date: 2026-11-21
  tags: [opencode,models,credits,subagents,pnpm]
  fact: In this environment paid OpenCode model IDs fail with 'Insufficient balance' (e.g. opencode/gpt-6.2-sol); free-tier opencode/tidepool-alpha-free works for implementer/reviewer subagents. pnpm is not on subagent PATH; prefix with /home/othman/.local/share/mise/installs/pnpm/12.21.0/ when running mask.

- id: environment-010
  date: 2026-11-23
  tags: [samba, repair-script, virbr0, cifs, void-vm]
  fact: Repair script for the host->Void shared folder: ~/test/setup-vm-samba.sh (executable; run with sudo -A available). It restarts smbd if it is only bound to 127.0.0.1, verifies virbr0/192.168.122.1:445, starts the VM if needed, remounts //192.168.122.1/vm in the guest via qemu guest agent, and installs drop-in /etc/systemd/system/smb.service.d/10-after-libvirt.conf with ExecStartPre waiting for virbr0. Root cause of recurring failure: smbd starts before libvirt creates virbr0 and binds only to loopback. Verified working 2026-11-23.

- id: environment-015
  date: 2026-11-26
  tags: [windows10-backup, sdc1, lean11, migration]
  fact: Windows 10 profile backed up from /dev/sda3 to E: (/dev/sdc1 mounted at /tmp/opencode/games) in ~/games/backup with a C:\-mirrored layout (Users\othman\...), 3.6 GB, verified 2026-11-26. Includes Desktop/Documents/Pictures/Videos/Saved Games, dotfiles, scripts, ALL .config + all home dot-configs, Downloads minus the 5.8 GB Win10 ISO, plus selected AppData configs (helix, Zed, Everything, UniGetUI, qBittorrent Local+Roaming). Excluded by user choice: Thorium profile, VS Code, OpenCode Local/Roaming, Tencent/BlueStacks, caches, NVIDIA/Python/PowerToys. Manifest at /tmp/opencode/games/backup-info.txt (outside the mirror). Windows partition mounted read-only at /tmp/opencode/win10 for inspection.

- id: environment-016
  date: 2026-11-26
  tags: [lean11, build-complete, daily-driver, iso]
  project: lean11-0-1-1-linux-x86_64
  fact: Daily-driver ISO built successfully 2026-11-26 in 46m45s: /home/othman/Downloads/OSimages/lean11/Win11_26H2_daily.iso (5.96 GiB), SHA-256 e4359bcd3e6a94fd4df2dc215f2d7e4c4fc5215153f29f3e537c205cfc9aeff6. Verified: built recipe identical to approved daily-driver-recipe.json (30 options, 107 privacy IDs), job stage done, lean11 info = Windows 11 Pro build 26300.9457. Build script at repo root build-daily-driver.sh. Next: test install in VM, then physical /dev/sda after Windows-side exports.

- id: environment-017
  date: 2026-12-01
  tags: [android-sdk,gradle,build,local]
  project: nuviomobile-enhanced
  fact: Local build env for NuvioMobile-Enhanced: sdk.dir=/opt/android-sdk (gitignored local.properties), platform android-37.1, NDK 28.2.13676358, build-tools 36/37 installed; GRADLE_USER_HOME=/home/othman/gradle. Cap Kotlin/Gradle JVM args at ~3g via -D flags (host has 15GB RAM).

- id: environment-018
  date: 2026-12-01
  tags: [tests,broken-test-suite,androidHostTest]
  project: nuviomobile-enhanced
  fact: At fix/android-external-player-picker (Dec 2026) the test source sets do not compile: ~12 stale files across androidHostTest/commonTest (broken string escape in HomeCatalogSettingsRepositoryTest.kt, missing constructor args in SmartDownloadsTest.kt, etc.). :composeApp:testAndroidHostTest is blocked; :composeApp:compileAndroidMain succeeds.

- id: environment-019
  date: 2026-12-01
  tags: [gradle,kotlin-daemon,memory,nuvio]
  project: nuviomobile-enhanced
  fact: NuvioMobile-Enhanced gradle.properties sets kotlin.daemon.jvmargs=-Xmx8192M and org.gradle.jvmargs=-Xmx12288M; on a 15GB host this pushes RAM into swap. -D overrides on the command line do not shrink an already-running/reused KotlinCompileDaemon. After builds, kill leftover KotlinCompileDaemon/GradleDaemon processes (pgrep -fa 'GradleDaemon|KotlinCompileDaemon') or pass --no-daemon plus -Dkotlin.daemon.jvmargs=-Xmx3g from a clean state.

- id: environment-020
  date: 2026-12-03
  tags: [obsidian,source-pdfs,backup,lecture-notes,extraction]
  project: obsidian
  fact: Source PDFs for Obsidian vault course notes live in /home/othman/Documents/backup/College/<year>/<term>/<Course>/ (mirroring src/College/...); the vault itself has no PDFs. For slide decks, pdfx may emit '(empty)' pages for image-only slides — render those pages with pdftoppm -png and read the image before summarizing (e.g. Computer Graphics Lecture-8 pp.15-18 hid a full worked viewing-transform example).

- id: environment-012
  date: 2026-12-03
  tags: [ai-job-search setup profile opencode fork private origin]
  fact: Private fork at /home/othman/work/forks/ai-job-search is OpenCode-native (.claude/ -> .opencode/, CLAUDE.md -> PROFILE.md, opencode.jsonc loads PROFILE.md, no permissions block). /setup ran 2026-12-03 via Path A and profile files are now populated from documents/ plus follow-up. git origin AhmedOsman101/ai-job-search is PRIVATE and not a fork. Upstream CI/tests stale and intentionally ignored.

- id: environment-013
  date: 2026-12-03
  tags: [ai-job-search egypt cairo profile setup languages nctu]
  fact: User of ai-job-search fork is in Cairo, Egypt (Nasr City), third-year NCTU student (ICT major, Software Development sub-major, degree expected 06/2028). Setup completed 2026-12-03: languages declared Arabic native + English fluent; search-queries.md configured for Egyptian boards (Wuzzuf, Tanqeeb, Sprout), LinkedIn and freehire, remote-first junior web roles with flexible hours/night shift.

- id: environment-021
  date: 2026-12-06
  tags: [texlive lualatex moderncv fontawesome5 academicons luatexbase texmf workaround]
  fact: On this Arch machine, cv/main_example.tex compiles with lualatex to exactly 2 pages after installing into ~/texmf (no sudo): fontawesome5.zip (~1.7MB) from CTAN, texlive-luatex package contents for luatexbase (~5.9MB download via pacman -Sp + bsdtar), and academicons.zip (~418KB). This avoids the 1.8GB texlive-fontsextra Arch package. Run mktexlsr after copying. Verified text layer is clean with literal email/phone and no (cid:) markers.

- id: environment-ddg-search-protocol
  date: 2026-12-06
  tags: [opencode,mcp,protocol,ddg-search,duckduckgo-mcp-server]
  fact: OpenCode v2.4.3 MCP servers default to protocol 'auto'; ddg-search (duckduckgo-mcp-server via uvx) serves only the 2026-07-28 protocol era and rejects the legacy initialize handshake, so a failed probe leaves it failed. Both opencode.json and opencode.jsonc pin ddg-search with "protocol": "2026-07-28". Supported protocol values: legacy, auto, 2026-07-28.

- id: environment-022
  date: 2026-12-13
  tags: [obsidian, C course, lectures, source pdfs]
  project: obsidian
  fact: Obsidian vault C course (yearThree/firstTerm/C): backup PDF numbering is authoritative and drifted from the vault. Lecture-5.pdf = 'Lec. 5 Files', Lecture-6.pdf = 'Lec. 6 Preprocessors', Lecture-7 = Threading, Lecture-8 = Enum/Error Handling/Bitwise. The vault Lecture-5.md originally held preprocessor content (from Lecture-6); it was rewritten as Files and the preprocessor note moved to Lecture-6.md. Always re-check the PDF title page against the note before summarizing.

- id: environment-023
  date: 2026-12-13
  tags: [college, C course, task solutions, code location]
  fact: The user's own C task solutions live at ~/work/college/adv-C/task-1.c, task-2.c, task-3.c (plus task-3.txt sample input and an assignment-2/ folder). Use them as the solution source when filling the Obsidian Task notes.

- id: environment-024
  date: 2026-12-26
  tags: [arch,desktop,xfce,kde,migration,plasma,nvidia]
  fact: User's Arch desktop runs Plasma 6.7.5 on X11 with SDDM (archcraft theme), NVIDIA GTX 660 using nvidia-470xx-dkms, 1440x900 HDMI monitor, PipeWire, NetworkManager; custom theme stack adw-gtk3-dark/Catppuccin-Mocha-Lavender-Dark, YAMIS icons, Bibata-Modern-Ice cursor, Kvantum NoMansSkyJux, sxhkd/copyq/ulauncher/kitty/dolphin/flameshot; planning migration from KDE to XFCE (X11).

- id: environment-026
  date: 2026-12-26
  tags: [kde,dotfiles,rustow,git,github,backup,push,ssh]
  fact: KDE backup finalized in rustow package Configs/kde (commit d698e720, pushed to GitHub main via SSH git@github.com:AhmedOsman101/dotfiles.git after HTTPS push timed out HTTP 408). Configs/kde now contains only sane config/theme/assets; runtime dirs (klipper, kactivitymanagerd, okular, KDE, ktouch, kate, kwrite, ark, knewstuff3, kscreen, kded6, krunnerstaterc, libkunitconversion, kpeoplevcard, stalefiles, .local/state, .config/session) were moved back to real $HOME, and kde package is linked per-file via rustow fold_ignore=["kde"] (5353 links). 9/10 Configs/kde-system root mappings are symlinked; only /etc/systemd/system/display-manager.service remains pending sudo/rustow link. gnupg gpg.conf already has explicit keyserver hkps://keyserver.ubuntu.com:443. Local unreachable history incl. rejected secret commit 25ccabd2 pruned.

- id: environment-027
  date: 2026-12-26
  tags: [arch,nvidia,gtx660,xorg,sddm,ignorepkg,nvidia-470xx]
  fact: Host has GTX 660 (Kepler GK106) on nvidia-470xx (EOL; incompatible with xorg-server 26.1+ ABI 28). Fixed 2026-12-26 by downgrading and pinning xorg-server/xorg-server-common (21.1.25-1), xf86-input-libinput (1.5.0-1), and xf86-video-dummy (0.4.1-3) in /etc/pacman.conf IgnorePkg; nettle3 is installed alongside nettle 4.
