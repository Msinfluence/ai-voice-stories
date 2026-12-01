# Stickman channel: session handoff

Everything from the research session of 1 December 2026, packaged so a new Claude Code session can continue without redoing the work.

## Goal

Launch a new narrated stickman-animation YouTube channel, get it into the YouTube Partner Program as fast as possible, then reach $100 a day from ads. Reference channels: Alan Becker (`@alanbecker`) and Nobody Gets In (`@nobodygetsin`).

## Where things stand

- **Done:** teardown of both channels' top 5 videos, comment analysis, niche and monetisation research, a channel position, a script template, a 12-video slate and a 60-day plan.
- **Rejected:** the first character design ("Flick", a stick figure with a teal headlamp). The owner looked at it and said "we could do a lot better". Treat the headlamp concept and the drawing in `channel-plan.html` as a placeholder, not a decision.
- **Next step:** redesign the recurring character using the `lemo-opuscar:lemo-opuscar` skill. That skill could not be loaded in the cloud session; it is installed on the owner's machine under `~/.claude/plugins/`.
- **Not started:** scripts, voice, animation pipeline, channel name.

## Files

| File | What it is |
|---|---|
| `channel-plan.html` | The full plan as one page (open in a browser). Also published at https://claude.ai/artifact/8CuNMhdnM3ariwHwDwnoB3 |
| `research/nobody-gets-in-teardown.md` | Top 5 videos: verbatim openings, rehook lines with timestamps, story beats, visual spec of the red-cap hero, comment themes |
| `research/nobody-gets-in-transcripts.txt` | Full timestamped transcripts of those 5 videos |
| `research/alan-becker-teardown.md` | Top 5 videos plus Animation vs. Math: openings, escalation cadence, character consistency, comment themes |
| `research/niche-and-monetisation.md` | Comparable channels, current outlier videos, sub-niche table, Partner Program thresholds, views needed for $100 a day |
| `reference-frames/` | Frame collages from Nobody Gets In videos 1–5 (`s_v*.jpg`, `s_d*.jpg`) and Alan Becker's top video (`c1.jpg`) |

## Key conclusions

1. Copy the craft of Nobody Gets In, not its zombies. The zombie "30 days trapped in a place" format peaked 6 Oct–6 Nov 2026 and is full of failing clones.
2. Open sub-niches: rules horror ("If your X ever does Y… don't Z", est. RPM $4.75–5.75), non-zombie disaster/confinement, and survival-logic explainers.
3. Avoid stickman "what if" (low RPM, made-for-kids risk) and Shorts (est. RPM $0.16).
4. Script pattern: second person, present tense; a two-sentence paradox, an exact time and a threat inside 15 seconds; a sting line every 25–40 seconds; numbered problems where each fix causes the next; end on an aphorism or one-line cliffhanger.
5. Viewers love a monster with a name and a routine, betrayals and real survival facts. They punish plot holes and numbers that don't add up.
6. Monetisation: 1,000 subscribers and 4,000 watch hours; one video past about 100K views usually delivers both. The watch-hour bar is reported to double to 8,000 on 1 Feb 2027 (press reports; verify on YouTube's help page).
7. $100 a day needs about 700K–1M views a month at an estimated $3–4.40 RPM. It depends on hits.

## Character brief for the redesign

Constraints that came out of the research (keep these whatever the design):

- Recognisable from one signature element that never changes, while clothes change per setting. Nobody Gets In uses a red cap; ours must not be a red cap.
- The hero is "you" in the narration, so he needs no voice or lip-sync.
- Works as a rigged puppet (separate head, torso, limbs) so he stays identical across videos. Nobody Gets In appears to use a vector rig, not image generation.
- Reads clearly in a thumbnail at small size against a dark, muted background.
- Adult-horror tone, not cute or child-oriented (made-for-kids classification kills revenue).
- Has two or three rules that never break, which give commenters details to spot (the rejected draft used: a light that flickers near danger, a battery counter on screen, a pocket pet that reacts early).

## Caveats on the research

- Videos were sampled in segments and extracted frames, not watched in full frame by frame.
- Audio was assessed on one Nobody Gets In video only; whether its narrator is human or synthetic is unresolved.
- Comments are about 20–30 top comments per video (skews positive) and were unavailable on Alan Becker's most-viewed video.
- RPM and revenue figures are NexLev estimates, not AdSense data.
- The screenshots mentioned in the original request never arrived.

## Prompt to start the new session

Run Claude Code in this repository and paste:

```
Read stickman-channel/HANDOFF.md and the files it lists. Then use the
lemo-opuscar:lemo-opuscar skill to redesign the channel's recurring stickman
character, following the "Character brief for the redesign" section. The first
design (Flick, the headlamp stickman in channel-plan.html) was rejected as not
good enough, so start fresh. Show me the options before going further.
```
