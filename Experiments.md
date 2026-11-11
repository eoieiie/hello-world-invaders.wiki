# Experiments

Owner: Byeongjoo. Every process change we make gets a card here: the problem, the change, what we expect, how we measure it, and the result. In Sprint 4 each card ends with keep, change or drop. Results are filled in by Dec 1.

---

## E1. Automatic review requests for screen and shared files

- **Problem:** PR #4 changed a screen and merged without the screen rules owner seeing it. Shared files (GameScreen, DrawManager, Screen, Core) affect everyone's work.
- **Change:** CODEOWNERS requests Jaeone for `src/screen/` and Hyeokjun for shared files (PR #7, merged Nov 9).
- **We expect:** screen rule problems are caught in review, before merge.
- **Measure:** share of screen PRs reviewed by the screen rules owner; screen rule bugs filed after merge.
- **Before:** PR #4 merged without the owner. The Nov 5 audit found four screens breaking the rules.
- **Result:** (Dec 1)
- **Decision:** (Dec 1)

## E2. Gradle cache and download retries in CI

- **Problem:** on Nov 9, Unit tests failed three times on main because the Gradle download returned HTTP 504 and then timed out. It is a required check, so this blocks every PR.
- **Change:** cache Gradle in the Unit tests job and let the wrapper retry the download (PR #15, HW-82).
- **We expect:** no CI failures caused by downloads.
- **Measure:** Unit tests failures caused by a download, per week; job time with and without the cache.
- **Before:** one run on main failed after three attempts (Nov 9).
- **First check (Nov 12):** a re-run on PR #15 restored the cache and skipped the download (Unit tests 31 s to 24 s). Main saved its own cache on its first run after the merge.
- **Result:** (Dec 1)
- **Decision:** (Dec 1)

## E3. Logging actual hours at planning (proposed, to agree on Nov 17)

- **Problem:** the workload table needs actual hours, but Sprint 1 closed with 9 of 35 Done items without hours, even after a reminder by name. (HW-73 was closed as a duplicate of HW-65, so it is not counted.)
- **Change:** at Tuesday planning, before the sprint is closed, everyone logs hours on their Done items in class. Two minutes.
- **We expect:** almost every Done item has hours, without chasing.
- **Measure:** share of Done items with actual hours, per sprint.
- **Before:** Sprint 1, 26 of 35 (74%) at sprint close.
- **Result:** (Sprint 2 and 3)
- **Decision:** (Dec 1)

## E4. Blocking comments and suggestions kept apart in review (proposed, to agree on Nov 17)

- **Problem:** when a review mixes required fixes with taste, the author does not know what must change before merging. The Week 11 lecture lists "separate blockers from suggestions" as a review practice.
- **Change:** start each review comment with `Blocking:`, `Suggestion:` or `nit:`.
- **We expect:** fewer review rounds and a shorter time from first review to merge.
- **Measure:** time from first review to merge; review rounds per PR.
- **Before:** Sprint 1 values on the Metrics page.
- **Result:** (Sprint 3)
- **Decision:** (Dec 1)

---

New automation or process changes need a card here before they are added (Working Agreement, section 8).
