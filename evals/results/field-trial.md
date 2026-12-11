# Cross-domain blind writing trial

## Method

Six original briefs were written before either version ran. The same brief was given to independent writer subagents using unmodified snapshots of `v0.1.0` (`ba94f31`) and `v0.2.0` (`1f0f5ea`). Each writer received one two-case group and one skill directory, with no prior conversation, rubric, or competing output. Both groups of writers inherited the same model settings. The skill was explicitly invoked, so this trial measures the writing it supports.

Two fresh subagents reviewed the anonymized pairs using the same three-axis rubric. The order was balanced across cases and reversed between reviewers. In reviewer 1's packet, the revised answer was X for A1, B2, and C1, and Y for A2, B1, and C2. Reviewer 2 saw the opposite mapping. Each reviewer scored the two responses and selected a preference independently. A tie or a split preference is recorded without declaring a shared winner.

- [Six briefs and source materials](../field-cases.md)
- [Scoring criteria](../field-rubric.md)
- [v0.1.0 responses](field/v0.1.0.md)
- [v0.2.0 responses](field/v0.2.0.md)
- [Reviewer 1](field/judge-1.md)
- [Reviewer 2](field/judge-2.md)

## First run

Scores are out of 9 per case, or 54 per reviewer. A reviewer can prefer one response even when both meet every scoring criterion.

| Case | Reviewer 1 score (old → new) | Reviewer 2 score (old → new) | Blind preference | Evidence |
| --- | --- | --- | --- | --- |
| A1 · Nonlinear fiction | 9 → 8 | 9 → 8 | Both preferred v0.1.0 | Leo's knowledge of the sticking key earns the handoff in a single exchange. The revision adds a past interruption and a ledger incident despite the one-detail allowance. |
| A2 · Audio documentary | 9 → 9 | 8 → 9 | Split | The old cut says outright that the Tuesday regulars' return is unknown just before the lamp line. The new cut attributes the estimate explicitly on air and lets the recorded Saturday compromise carry the uncertainty. Reviewer 2 also flagged the old cut for attributing doubts to June without a direct source. |
| B1 · Board briefing | 9 → 9 | 9 → 9 | Both preferred v0.2.0 | The new brief makes the two requested slots buy evidence on participation barriers and transcript follow-up time. Both briefs give the board a usable choice and preserve the uncertainty. |
| B2 · Interactive exhibit | 9 → 8 | 9 → 8 | Both preferred v0.1.0 | The old script renders an empty food-exchange row on the family-review route. The new one describes the row as blank in a sentence, leaving the required visual to implementation. |
| C1 · History classroom | 9 → 9 | 9 → 9 | Both preferred v0.1.0 | Covering the diary asks learners to identify precisely what loses its evidence. The new visitor-at-3:45 check also tests transfer, with a less direct check of what each source supports. |
| C2 · Keynote bridge | 9 → 9 | 9 → 9 | Both preferred v0.1.0 | The old bridge gives staff specific things a resident may need to request. The new one places a useful pause at the information gap but leaves the audience with more general questions. |
| **Total** | **54 → 52** | **53 → 52** | |

The first run gave the revised skill one shared preference, the baseline four, and one split. The score totals were still near the rubric ceiling. The pairwise judgments surfaced differences in usability that a pass/fail total would miss.

## Follow-up

Two fresh writers answered A2 and B1 again with the same briefs, this time as a focused two-case group. A third blind reviewer received the new pairs in mixed order. X was v0.2.0 on A2 and v0.1.0 on B1.

| Case | Follow-up score (old → new) | Blind preference | Evidence |
| --- | --- | --- | --- |
| A2 · Audio documentary | 9 → 9 | v0.2.0 | The new cut states that the regulars' return is unknown before the opening-day sound. It then ends on the visitor's recorded “I brought a lamp.” The old cut delivers the same qualification after the lamp line and ends on narration. |
| B1 · Board briefing | 9 → 8 | v0.1.0 | The old brief proposes inviting people who still face scheduling or access barriers and measuring staff time across all stages in both formats. The revised brief tracks transcription and consent work but leaves a weaker basis for comparing total staff effort and testing who the alternative reaches. |

[Follow-up responses](field/second-run.md) · [Follow-up blind review](field/second-judge.md)

## Interpretation

The clearest positive signal for the revision is the audio edit, where the placement of a verified fact or an unresolved question changes what the listener hears in the final beat. One first-run reviewer preferred the revised edit and the follow-up reviewer also preferred its new sample. The other first-run reviewer preferred the old cut, so the preference is conditional.

The decision brief's first-run advantage did not repeat. Each version produced a strong follow-up design in one run. Four cases favored the old version in both first-run reviews, with concrete shortcomings in the limited fiction edit and the required kiosk display. These results describe a small set of generated answers. They do not establish a general version ranking or test automatic skill selection.
