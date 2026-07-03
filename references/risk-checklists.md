# Risk Checklists

Pre-flight checklists. Run the relevant one before acting.

## Before any production change

- [ ] Target environment confirmed (prod / staging / local)?
- [ ] Backup taken (timestamped copy or git commit/tag)? Location noted?
- [ ] Change scoped — every edited line traces to the task?
- [ ] Rollback path known and stated?
- [ ] Verification method defined before the change?
- [ ] No secrets touched or exposed?
- [ ] Unrelated systems untouched?

## Before a release / ship decision

- [ ] Change is small and reversible, or staged rollout planned?
- [ ] Verified locally (tests / lint / manual check)?
- [ ] Verified against live-like environment if behavior depends on it?
- [ ] User-visible copy reviewed (Chinese, correct tone)?
- [ ] Monitoring exists to detect failure after release?
- [ ] Announcement needed? (use templates/user-announcement.md)

## During an incident

- [ ] Read-only diagnostics first — no edits during diagnosis.
- [ ] Impact scoped: who, what, since when?
- [ ] Evidence collected (logs, timestamps, error rates) before theorizing?
- [ ] Root cause distinguished from contributing factors?
- [ ] Immediate fix separated from long-term prevention?
- [ ] Backup taken before applying the fix to prod?
- [ ] Post-fix verification done and stated?

## Secrets

- [ ] No keys/tokens/passwords/cookies in output, docs, memory, or Skill files.
- [ ] Secrets referenced by name/location only (e.g. "`API_KEY` in `.env`").
- [ ] If a secret was exposed anywhere: recommend rotation immediately.
