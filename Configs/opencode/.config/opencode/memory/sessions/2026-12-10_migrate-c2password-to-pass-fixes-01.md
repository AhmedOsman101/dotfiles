# Fixed migrate.ts C2Password → pass migration regressions

**Date**: 2026-12-10
**Checkpoint**: 01
**Context**: auto
**Project**: /home/othman/Documents/backup

Reviewed encrypted/safe/migrate.ts, wrote report to docs/code-review/2026-12-10-migrate-c2password-to-pass.md, then fixed all actionable findings. Fixes: await cmd.exited before reading exit code; merge process.env into Bun.spawn env; remove c2password.ts top-level console.log; sanitize empty/overlong/dot-prefixed entry names and report originals; dedupe login fields only when values match; normalize bare base32 TOTP into otpauth://; report would-add count in TESTING mode. Added migrate.test.ts with 14 bun:test tests at three approved seams (transform, transformName, insertEntry + CLI dry run). Verification: bun check clean, bun test 14/14, end-to-end run into fresh /tmp/.password-store added 6/6 with Failed: 0. Throwaway GPG key and test store deleted after each run. Work left uncommitted on main; finishing menu presented.
