# Preferences

- id: preferences-001
  date: 2026-11-16
  tags: [markdown,obsidian,vitepress,notes-site]
  project: obsidian
  fact: User values Markdown universality for notes (Obsidian compatibility, plain-text diffs, deterministic AI generation) and does NOT want to abandon Markdown source of truth lightly; wants interactivity (graphs/charts/visualizers) in AI-generated summaries without losing that.

- id: preferences-002
  date: 2026-11-19
  tags: [web-research,ddg-search,tools]
  fact: For web research, use the ddg-* code-mode tools (ddg-search.search / fetch_content / expand_link) instead of websearch/webfetch.

- id: preferences-003
  date: 2026-11-19
  tags: [web-research,browse,cloudflare]
  fact: If ddg-search fetch hits a Cloudflare/403 page, use the browse MCP tools instead of retrying or asking the user to paste the page.

- id: preferences-004
  date: 2026-11-26
  tags: [advice-style, privacy-tweaks, lean11, autonomy]
  fact: When advising othman on system/privacy tweaks, do not be paternalistic or label his choices 'extreme'. Present each option neutrally with its cost/benefit and let him choose. He considers smartscreen-apps-off, smartscreen-edge-off, hibernation-off (fast startup breaks dual boot) and edge-bing-ad-free perfectly sane and wants them kept. For lean11 recipe reports he wants todo-style markdown checklists with an 'enable/keep' section and a 'remove' section that he can tick himself.

- id: preferences-005
  date: 2026-11-26
  tags: [file-location, reports, working-directory]
  fact: othman wants new report/output files written in the current working directory (default: /home/othman/programs/lean11-0.1.1-linux-x86_64) instead of ~/Documents. Both existing reports (Win11-ISO-comparison-and-lean11-daily-driver.md and lean11-daily-driver-checklist.md) are present there.

- id: preferences-006
  date: 2026-11-26
  tags: [browser, helium, thorium, chromium, ungoogled-chromium, sync, floccus, git]
  fact: User runs Thorium Browser (thorium-browser-avx2, Chromium-based) on Linux and is moving to Helium (ungoogled-chromium based); wants cross-device sync between phone and PC. Chose Floccus with Git-over-HTTPS for bookmarks and also wants browsing history sync (Floccus cannot do history).

- id: preferences-007
  date: 2026-11-27
  tags: [data-recovery,rsync,backups,blocking-jobs,no-timeout]
  fact: For data rescue the user wants file-level copies of actual files (rsync), never raw block images that waste space on unallocated sectors; prefers the copy to block boot before the desktop loads, with no timeout, rather than running in the background.

- id: preferences-008
  date: 2026-12-01
  tags: [shell,yes,yes.sh,cpu]
  fact: Use /home/othman/scripts/yes.sh instead of /usr/bin/yes in pipelines that need infinite 'y' input (e.g. sdkmanager prompts) — user says it uses less CPU.

- id: preferences-009
  date: 2026-12-01
  tags: [builds,github-actions,ci,local-machine]
  fact: For NuvioMobile-Enhanced (and similar heavy KMP/Android builds), prefer running full APK builds on GitHub Actions rather than locally: user's machine is an i3 10th gen with 16GB RAM and local Kotlin compilation takes 30+ minutes. Use workflow_dispatch on the fork, keep local work to compile/test checks.

- id: preferences-010
  date: 2026-12-03
  tags: [communication async written stutter job search privacy]
  project: ai-job-search
  fact: User stutters and prefers written/async communication, remote work and flexible hours; frequent live calls and social events are draining. Never disclose the stutter in CVs, cover letters or employer-facing reports; flag high-live-communication roles for his judgment rather than auto-rejecting. Interviews should use prepared written answers and extra time where possible.

- id: preferences-011
  date: 2026-12-03
  tags: [junior positioning no leadership claims team member]
  project: ai-job-search
  fact: Never frame the user as a team lead or senior, and never claim consultant positioning. SBS Holding work was as one of 11 developers on a flat team with no designated lead (57 of 294 commits); he is a junior with no full-time 9-to-5 record. Earlier resume wording 'Led development' was wrong and was corrected.

- id: preferences-012
  date: 2026-12-04
  tags: [writing,american-english,spelling,style]
  fact: Use American English spelling in all writing — no British forms (colour/neighbour/behaviour/centre/modelling). User explicitly dislikes British spelling.

- id: preferences-013
  date: 2026-12-04
  tags: [visualizers,mermaid,notes,obsidian,teaching]
  fact: For algorithm/process notes, prefer interactive Vue visualizers over Mermaid flowcharts when the concept needs visuals (filling algorithms, Bresenham, raster scan, clipping, projections). Simple linear 2-4 node flowcharts are fine as Mermaid.

- id: preferences-014
  date: 2026-12-06
  tags: [cv colour neutral black headings distinct link colours moderncv]
  project: ai-job-search
  fact: For CVs, the user wants moderncv headings/names/bullets in neutral black (framework default blue/cyan looked bad), but hyperref linkcolor=black, filecolor=magenta and urlcolor=blue must remain distinct. Applied in cv/main_example.tex and 05-cv-templates.md; CV still compiles to exactly 2 pages.

- id: preferences-015
  date: 2026-12-06
  tags: [job board scraping rate limits pacing browse]
  project: ai-job-search
  fact: Never fire rapid automated query loops at job boards (Wuzzuf banned the session with Error 1015 after 9 back-to-back navigations). Use one search at a time with human pacing, or ask the user before bulk searching. If a board rate-limits, stop immediately and report it.

- id: preferences-016
  date: 2026-12-10
  tags: [code-review, report location, docs, chat output]
  fact: Write full code-review reports to a docs/ file (docs/code-review/YYYY-MM-DD-<slug>.md), not inline in chat; give only a short pointer and headline in chat.

- id: preferences-017
  date: 2026-12-10
  tags: [node,npm,npx,pnpm,bun,javascript,package-manager]
  fact: User rule: never run node/npm/npx in this environment; use pnpm or bun for JavaScript instead.

- id: preferences-018
  date: 2026-12-11
  tags: [code-review,independent-report,prior-reviews,pass-gui]
  project: pass-gui
  fact: For pass-gui full codebase reviews, write an independent report BEFORE reading any existing docs/code-review/* files; afterwards diff prior reviews and add only claims re-verified against source. User has four prior reviews and expects this ordering.

- id: preferences-019
  date: 2026-12-13
  tags: [summaries, readtime, study notes]
  fact: For C course material, the user accepts longer summaries: C is understanding-heavy, so exceeding the source readtime is okay (stated 2026-12-13). Do not cut testable detail just to satisfy readtime.

- id: preferences-020
  date: 2026-12-17
  tags: [grilling,questions,batches,planning]
  fact: User allows batched clarifying questions when needed (a single question is also fine) and wants planning before implementation.

- id: preferences-021
  date: 2026-12-26
  tags: [markdown,report,output,file,docs,directory]
  fact: When the user asks for a Markdown report, write it to an actual Markdown file inside the current working directory's docs/ directory (create docs/ if needed; e.g. $PWD/docs/<name>.md), not just chat output or the repo root.

- id: preferences-022
  date: 2026-12-27
  tags: [shell, timeout, app execution]
  fact: Always run the app with an explicit timeout so it cannot hang forever; user AFK sessions authorize incremental commits and small-wins-first execution.

- id: hellix-blood-path
  date: 2026-12-29
  tags: [blood,path,hellix]
  project: hellix
  fact: In /home/othman/work/forks/hellix, `blood` is already on PATH (~/.blood/bin). Never prefix shell commands with `export PATH="$HOME/.blood/bin:$PATH";`.
