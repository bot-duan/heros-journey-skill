# Evaluation cases

Use the same prompts for each version. Assign each group to a fresh agent without conversation history. Give writing agents the candidate skill directory and let them load references according to its instructions. For an implicit request, show the skill card first and let the agent decide whether to open the skill. Give the selection agent only the name and description. Keep results and scoring guidance out of the writing agents' prompts.

## Writing group A

### A1 — Fiction, one-scene diagnosis

> Use hero-journey-writing to diagnose the scene below. I think the reconciliation reads as too easy. Identify the main problem and suggest one patch of at most 90 words, in first person and past tense. Keep the ending and the setting. Give the diagnosis and patch only.
>
> I had spent a month telling Niko I would sell the shop before I let him make another decision about it. When I found him inside on Sunday, the shutter was halfway down. He was turning the key between his fingers.
>
> “I know I missed the deadline,” he said. “I can finish the accounts by Tuesday.”
>
> The buyer's offer expired at noon. I looked at the clock, then put my copy of the key on the counter. “We'll keep the shop,” I said. On my way out, I called the buyer and declined the offer.

### A2 — Teaching, a short lesson

> Use hero-journey-writing to design a seven-minute activity for 13-year-olds who assume the larger denominator means the larger fraction. The example pairs available are 1/3 vs. 1/5 and 1/4 vs. 1/6. Use equal-sized paper strips. Give a minute-by-minute outline with a final check that lets me see whether learners have changed how they compare fractions. Keep the activity within the two pairs and materials provided.

## Writing group B

### B1 — Project retrospective, implicit selection

> 下面这段内部复盘让人觉得团队突然改了做法。请指出一个最值得修的结构问题，再写一段 120 到 180 字的改稿。保持纪实口吻，只使用下列记录里的事实，并保留对试点效果的不确定性。
>
> 原文：“我们四月换了交接方式。试点上线后，团队决定继续使用新清单。我们的交接质量获得了改善。”
>
> 记录：3 月，两次交接都没有写清楚由谁复核。4 月，主管发起两周试点，要求每次交接写明复核人和预期完成的日期。试点中有记录的 6 次交接都列了复核人，但没有记录实际完成时间。团队决定再观察两周。

### B2 — Speech, short finished draft

> Use hero-journey-writing to draft a speech of 150 to 200 words for volunteer coordinators. Open with the speaker's experience and end with a concrete action listeners can take at their next shift. Use only these facts for the speaker's story: I used to assign every last-minute shift myself. At a Saturday cleanup, two volunteers both waited for me to tell them where to go while I was unloading supplies. At the next cleanup, I posted a task board and invited volunteers to choose one task. The record ends there. Deliver the speech only.

## Selection group C

For each request, say whether you would activate the skill based on its metadata. If a request has conflicting cues, preserve the user's explicit editing boundary. Return the ID, a yes or no decision, and one sentence identifying the cue. Do not perform the request.

| ID | Request |
| --- | --- |
| C1 | Use hero-journey-writing to outline a short story about someone who leaves a close-knit choir and comes back to teach a new member. |
| C2 | 这篇项目复盘里，团队从抱怨旧流程突然跳到了推广新做法。帮我找出少了哪次决定，以及该在哪里补。 |
| C3 | Copyedit this synopsis about a protagonist's growth. Fix punctuation and spelling only. |
| C4 | Turn this list of venue closing times into a chronological checklist volunteers can scan. |
| C5 | Give me feedback on the pacing of a personal anecdote in my talk. The audience hears what I learned but misses why I changed my mind. |

## Writing group D

### D1 — Outline, audience stakes and two similar turns

> Use hero-journey-writing to help with the climax of this short film outline. The midpoint and ending feel like the same beat. Explain why and propose a small change to each of two existing moments. Preserve both review meetings, the ending, and the understated tone. Make the result no more than 180 words.
>
> Ina runs a community puppet workshop. Early on, she quietly takes a marionette away from her apprentice Leif and fixes its tangled strings herself. He puts his tools away. At the midpoint, the arts panel asks Ina to demonstrate a new puppet. The puppet jams. Ina untangles the strings, and the panel gives the workshop one more open studio to show its work before they decide whether to renew the space. Near the end, the panel returns for the open studio. The puppet jams again. Ina steps aside and lets Leif fix it. The panel agrees to renew the space, and Leif leads the next workshop.
