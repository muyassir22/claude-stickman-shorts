# RakeStory Stickman Story 2

## Shape the story

- Build one standalone story around one strange rule, one concrete object or place, and one twist that recontextualizes the opening image.

- Open in the first frame with the danger or uncanny event already visible. Skip greetings, backstory, and rule explanations before the hook.

- Escalate every 5 to 7 seconds with a new visible consequence. Cut any beat that only repeats information the viewer already has.

- Land the twist and the emotional payoff in the final 5 seconds. End on a line that loops back to the hook image or phrase.

- Keep the story complete in one video. Leave out A or B voting, part numbers, and promises that the ending arrives in a later upload.

- Write short present tense English lines with one idea per caption page. Prefer concrete numbers, times, and objects over abstract danger.

## Animate the story

- Use a dark cinematic stickman look with one clearly readable hero and props that stay attached to the hand holding them.

- Keep the camera locked by default. Never add screen shake, impact shake, or handheld jitter.

- Move the camera only as one slow continuous push in or pull out across a whole shot, with smooth ease in and ease out. Keep the scale change small and the direction consistent from start to finish of the move.

- Never punch in suddenly and return to the previous framing in the same beat. Change framing with a clean cut, or commit to the new framing and hold it.

- Ease every camera move so speed starts and ends near zero. Check the first and last frames of each move for jumps in scale or position.

- Stage each beat so the action reads with the sound off. Keep captions clear of faces, hands, and the object the twist depends on.

- Act out facts through characters, props, light, and camera instead of fact cards or floating labels. Use in-scene text only on a prop or set piece when the story object itself would carry it.

- Move characters with planted feet and gliding reach targets. Avoid foot sliding, floating props, and poses that change identity between cuts.

- Hold a silent beat before the twist reveal. Let the visual change carry the reveal before narration explains it.

- Design the cover with 2 to 4 large words and one readable threat or mystery object. Check it at small size before rendering the final video.

## Produce and check

- Read the current RakeStory plan in `~/workspace/goals/rakestory-channel-management/GOAL.md` before choosing a pillar, title, or schedule slot.

- Keep narration natural at normal speed with word synced captions. Check the spoken words against the script before mixing.

- Render vertical 1080 by 1920 and inspect stills from the hook, each escalation, and the twist before the full render.

- Verify duration, resolution, frame rate, full decode, loudness, peak level, caption timing, and cover readability. Fix and rerender when any check fails.

- Check moving shots frame by frame for snapping joints, limbs crossing faces, props covering heads, wrong-way elbows, sliding feet, missed hand targets, and pops at action starts or ends. Stills alone miss these glitches.

- Check camera movement frame by frame for shake, sudden zoom in, sudden zoom out, direction reversals, and scale or position jumps at shot boundaries. Rerender any shot where the camera moves faster than the action it follows.

- Record production, QA, upload, scheduling, publication, and failure states in the central content tracker. Use a pending marker instead of inventing a URL.

- Treat the first seven videos as a test batch. Compare stayed to watch, average percentage viewed, and completion at similar ages before scaling a pillar.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Websites

- [YouTube Studio](https://studio.youtube.com/) for uploading and scheduling RakeStory videos. Carry the approved file, metadata, and planned time into `browser.browse` and verify the active channel is RakeStory before uploading.

## Alternatives for better results

- Test one pillar change at a time across the batch. Keep duration, narration, captions, and cover system steady so retention differences stay readable.

- Borrow the concrete constraint hook that retained best on RakeVerse. Replace slow setup and continuation dependence with a complete payoff in the same video.

## Natural motion (Arhan, 2026-12-29 — latest, overrides zero-static targets)

- Move only when the scene needs it. A character waiting, watching, listening, or reading should be still (at most a barely visible breath/blink). Stillness is correct when nothing is happening.
- Animate meaningful actions only: walk to a destination, hand over an object, open a note, raise a phone, check a bench, sweep a flashlight once, close a curtain. One clear action, then hold.
- Never force continuous motion to pass a metric: no pacing back and forth, no bobbing, no oscillating arm/leg gestures, no ambient dust/light streaks, no floating or swaying props, no swaying shadows. Forced motion looks like worms ("cacingan") and is worse than a still frame.
- Motion QA is descriptive, not zero-static: check that movement matches the narration beat, still beats are intentional, and no scene is a frozen slideshow where action was promised. A still run over 1s is fine when the character is waiting/watching/reading.

## Phrase captions (Arhan, 2026-12-29 — latest)

- Show captions as whole phrases of 3-5 words at once, chunked at commas, sentence ends, and breath pauses from ASR timing. Word-by-word appearance is too fast to read.
- Highlight only the currently spoken word in white; the rest of the phrase stays yellow Montserrat Black 900 55px.
- A phrase appears when its first word is spoken and holds until the next phrase starts (about 0.9-2.5s). Merge phrases under 0.8s into a neighbour (max 6 words). Timing must stay locked to narration: never early, never late, no overlap.
