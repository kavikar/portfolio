# Improvements

Last scan: 2026-12-07 · Source: review of a 13-tool "personal AI ecosystem" prompt
against this repo. Process: `.claude/skills/improvement-scan/SKILL.md`.

## Next up

| #   | Improvement                                                          | Verdict   | Effort | Evidence                                                                                       |
| --- | -------------------------------------------------------------------- | --------- | ------ | ---------------------------------------------------------------------------------------------- |
| 1   | Add AERE (ai-evaluation-framework) to the projects list              | Adopt     | S      | `src/data.ts` `projects` has no entry for it; it is the strongest LLM-evaluation project       |
| 2   | Keep an evidence-backed accomplishment log, outside this public repo | Adopt     | S      | Project descriptions in `src/data.ts` are hand-written; no record links them to commits or PRs |
| 3   | Short demo video per featured project                                | Prototype | M      | Only GameNight has a banner and a live demo link                                               |
| 4   | Privacy-friendly page analytics                                      | Later     | S      | No analytics today; Vercel Web Analytics needs no new service                                  |

## Details

### 1. Add AERE

- **Problem** (verified): the AI-assisted engineering skills in `src/data.ts` have
  no project that proves them in public code. AERE has 169 passing tests, 93%
  coverage and green CI (its `IMPLEMENTATION_STATUS.md`).
- **Proposal**: one `projects` entry. Use only facts that file states as verified.
  The owner writes or approves the wording.

### 2. Accomplishment log

- **Finding** (verified via its README coverage): `latent-spaces/brag` does **not**
  track accomplishments. It turns a project into a short launch video. The idea
  still matters.
- **Proposal**: a private file or repo with one record per accomplishment: date,
  project, problem, contribution, result, evidence link (commit/PR), status
  `verified` or `estimate`, and confidentiality. Portfolio and résumé text is drawn
  only from `verified` public records.
- **Risks**: never put employer details here. This repo is public.

### 3. Demo videos

- **Proposal**: try `brag` on one public project (GameNight) and judge the result
  before using it elsewhere. Do not publish automatically.

## Considered and rejected

| Idea                  | Why not                                                                                     |
| --------------------- | ------------------------------------------------------------------------------------------- |
| Self-hosted Plausible | One more server for a static site. Use Vercel's analytics or hosted Plausible if #4 happens |
| Penpot redesign       | The hand-written CSS ships at ~3 kB gzipped; there is no design problem to solve            |

## Done

| Item | Commit |
| ---- | ------ |
