---
name: elevenlabs-code-video-pipeline
description: Create original narrated Shorts with code-rendered 2D characters in a 3D world, 8-bit animation, or full 3D. Use the ElevenLabs MCP connector for narration, word timings and optional assets, then build, time, render, and check the film in a code-capable environment. Use for making or revising a Short, not copying an existing creator or automatically publishing it.
---

# ElevenLabs Code Video Pipeline

Turn one original story into a finished animated Short. Choose a visual style, build the scenes with code, and use the ElevenLabs MCP connector for the voice and any generated assets.

This file contains workflow instructions only. It does not install software, connect accounts, include a rendering engine, or supply copyrighted media. It needs a code-capable assistant with the ElevenLabs connector. ElevenLabs does not render the film: your code does. If the connector's tools are missing, ask the user to connect it, or to upload their own narration file, and carry on with the parts that do not depend on it.

A pasted script with no other instruction is a request to make the film from it. Use the script as written.

## Start with the brief

Read the user's request and attached materials first. Preserve an approved script, style, voice, and duration. Ask only for a missing decision that materially changes the film. Otherwise choose a reasonable default, state it briefly, and proceed within the authorized scope.

Establish:

- **Story:** the script or the question the film will answer.
- **Style:** 2D characters in a 3D world, 8-bit, or full 3D.
- **Length:** the requested duration or maximum. Do not treat 61 seconds as a platform requirement.
- **Voice:** a supplied recording or an ElevenLabs voice.
- **Output:** default to a vertical 1080 × 1920 MP4 at 30 fps, unless the user specifies otherwise.
- **Constraints:** locked wording, permitted references, budget, and any assets that must remain unchanged.

For a separate style version, agree from the request what must carry over. If the user asks for the same narration and timing, preserve the original audio and timeline. Do not claim that a new version's voice or length matches the original unless verified.

Do not require the user to configure a render engine if you can select an appropriate available one. Do not silently change the story to fit a convenient template.

## 1. Check the story and write for the screen

Use historical events, everyday mechanisms, real experiments, or clearly identified thought experiments. Research facts using credible sources, preferably primary or institutional sources. Open the sources rather than relying on a search summary. Keep a small internal source record for dates, numbers, and causal claims. A source is evidence, not permission to reuse its wording or media.

Write original narration in natural spoken English unless the user requests another language. Keep the explanation clear enough to follow without pausing. A useful structure is:

1. **Hook:** a concrete question, surprising result, or apparent contradiction.
2. **Build:** two or three connected details that make the question more interesting.
3. **Explanation:** show the mechanism or decision that changes the story.
4. **Payoff:** answer the opening question with a consequence or final detail that follows from the evidence.

This is a flexible structure, not a fixed phrase sequence. Do not force “You see,” invent a twist, or copy another narrator's cadence. Avoid empty introductions and suspense that never pays off.

For history, distinguish documented facts from disputed accounts. For science, distinguish an observed experiment from a hypothetical scenario. A “last person on Earth” story is a thought experiment, not a real experiment. Do not invent participant numbers, research findings, quotations, earnings, or view counts.

Write to the requested duration, then test with the actual voice. If the first take is too long, tighten the script before speeding up speech. Four words per second is not a requirement. Preserve intelligibility and meaningful pauses.

Do not promise virality, a specific income, monetization approval, or a guaranteed audience response.

## 2. Check the tools, then make the narration

Load the connector's current tool list before calling anything. Do not invent tools, model IDs, voice IDs, or results.

| Need | ElevenLabs tool | Notes |
| --- | --- | --- |
| Find a voice | `creative_list_voices` | Filter by language and use case. |
| Narration | `creative_generate_speech` | Default model `eleven_v4`. |
| Check progress | `creative_get_flow_run_status` | Returns download links, duration and, for speech, word timings. |
| Timings for a supplied recording | `creative_transcribe_audio` | Upload the file to a flow first. |
| Optional flat assets | `creative_generate_image`, `creative_edit_image` | Costumes and props for the hybrid style. |
| Optional supporting clips | `creative_generate_video` | Does not replace the code-rendered scenes. |
| Optional music and sound effects | `creative_generate_in_flow` | Or synthesize simple effects in code. |

The `agents_*` tools build voice agents. They are not part of this workflow.

### Voice

- Pick a clear narrator suited to explanation and say which one you chose. **Daniel (Steady Broadcaster)** is a good first choice if the list returns it. A user's explicit choice wins. Take voice IDs only from `creative_list_voices` or the user.
- Send only the words to be spoken, plus any audio tags you mean to use. Keep one voice and compatible settings throughout a film.
- Do not clone a real person's voice without the necessary permission.

### Spending credits

- Set `generations_count` to 1 unless the user asks for several takes. The default makes two and charges for both.
- Use `estimate_only` to check cost. Before a video or several images, tell the user the cost and wait for agreement.
- Every generation call charges. Never repeat one to retry. If it reports that free generations are busy, stop, say that nothing was charged, and let the user decide when to try again.
- Do not add material unapproved spend.

### Download and timing

1. Poll the run status, waiting the stated interval, until it completes or fails.
2. Download the audio. If the network blocks the first host, use the returned fallback link. If both are blocked, ask the user to allow the host or upload the file.
3. Save the returned word timings. Drive captions, shot boundaries and visible events from them.
4. Check that the returned words match the approved script.

Signed download links expire and may identify the account. Do not commit them to a repository or put them in shared files.

Before the narration exists, you may build the visuals on estimated timings. Keep all timings in one data file so they can be refitted, and say that a silent preview is not the finished film.

## 3. Build the visual plan

Map the narration to a short shot list. Each beat should have a clear visual subject and a reason to exist.

Record the beat's start and end time, narration, subject, action, camera, transition, and sound event. Keep these timings in one editable timeline used by rendering, captions, and audio.

Show cause and effect. If a clock solves a navigation problem, show the information it provides and how it is used. If a shape changes stress, make the difference visible. If a person disappears from a city, show the specific systems that stop working. Attractive scenes alone do not explain the idea.

Use original, user-owned, licensed, or verified public-domain inputs. Do not import another channel's script, frame sequence, character design, soundtrack, or screenshots as a production template. Broad styles such as pixel art, flat characters, and 3D animation are suitable starting points; develop a distinct setting and composition for this story.

### A. 2D characters inside a 3D world

Use Blender or another available renderer capable of 3D lighting, geometry, shadows, and camera animation. Blender may run in the background.

- Build real 3D sets with consistent scale, surfaces, light, and physical depth.
- Draw simple flat heads, facial expressions, hands, and line limbs in code. Draw them in code, or generate only the illustrated assets the scene needs, such as costumes, hair, hats, maps, and letters.
- Do not assume generated images have real transparency. A drawn checkerboard is not an alpha channel. Request a flat, solid background in a color absent from the subject, remove it with code, then check the alpha channel and edges.
- Keep proportions consistent by reusing an approved asset as a reference image. A costume asset can be headless because the head is drawn separately; the final character must be complete.
- Place the 2D parts on transparent planes in the 3D scene. Keep the face readable as the camera moves. Ground the feet, align held props with the hands, and allow believable shadows and occlusion.
- A moving platform needs local coordinates. A character on a ship must turn toward the camera in the ship's coordinate space, rather than sliding or rotating incorrectly as the ship moves.
- Use expressions, gaze, arm poses, and simple body motion to communicate action. Do not claim that the image model generated expressions drawn by code.
- Keep characters legible on a phone. Avoid sets or props hiding the face or swallowing the action.

Use camera movement to reveal information. If a continuous moving sequence is requested, hide transitions behind actual foreground objects or a motivated whip. Match direction, brightness, and color across the join. Check the outgoing and incoming frames; a mid-shot preview cannot reveal a bad cut.

### B. 8-bit / pixel-3D

Use an original browser/WebGL scene or another available code renderer. Choose a low internal resolution and upscale with nearest-neighbor filtering. For example, 270 × 480 becomes 1080 × 1920 while keeping the pixel grid crisp.

- Build original low-detail geometry, sprites, textures, and a coherent limited palette.
- Do not use recognizable game characters, ripped sprite sheets, branded interfaces, or a game's distinctive assets.
- Make the mechanism readable through movement, color, or a simple cutaway. Use labels only when they improve understanding.
- Keep text and silhouettes readable at the internal resolution. Avoid mixing crisp pixels with accidental blurry interpolation.
- Move the camera when the story needs a reveal or change of scale. Hold long enough for the viewer to understand a new idea.

### C. Full 3D

Blender with physically based materials suits a realistic result. A browser renderer such as three.js suits a stylized result when the environment supports it. Do not present a flat illustration, a generated video clip, or an unrendered model as the finished 3D render.

- Build or generate original geometry. Inspect any generated model from several angles before staging it.
- Check scale, orientation, topology problems, unwanted text, and materials. Remove accidental logos and unrequested markings.
- Use bevels, material roughness, coherent lighting, and appropriate camera distance to make objects readable.
- Favor a clear mechanical demonstration over decorative detail. A cutaway or simplified object is acceptable when the simplification does not change the claim.
- Avoid recognizable brands or exact protected product designs unless the user's rights and intended use have been established.

For an engineering story, distinguish a visual analogy from a validated simulation. Do not label an illustrative stress or pressure animation as measured scientific output.

## 4. Implement a fresh, reproducible project

This file has no companion engine or helper scripts. Do not call paths or import modules that you have not created. Write the necessary project files in the current workspace.

Separate the script, timeline, assets, scene code, audio, captions, renders, and final exports. Add a short run note with the actual commands and dependencies used. Use normally installed libraries under their licenses; do not package someone else's source code or remove its notices.

Before building the full film:

1. Check which renderer, browser, audio tools, and encoder are available. Reuse installed tools; add a missing dependency only when needed and permitted.
2. Render a still from the intended scene setup.
3. Render a short moving test with the voice and camera timing.
4. Inspect the test, correct visible problems, then build the remaining shots.

If code execution or a required renderer is unavailable, state the specific limitation and provide the runnable project or the next possible setup step. Do not say the film is generated when only the prompt or source code exists.

Make each frame reproducible from its frame number or time. Avoid wall-clock timing, accumulated browser animation state, and unseeded randomness. The same timestamp should produce the same scene when rendered alone or in a batch.

Define stable scene anchors for characters, props, and camera targets. Keep action, camera, mouth movement if used, captions, and sound events on the shared timeline. Test at least one frame near the start, middle, and end of each shot.

Render into a new versioned folder. Do not overwrite a delivered version while experimenting. Avoid concurrent heavy local renders when they cause memory pressure or missing frames. Use cloud rendering only when available and authorized; shut down rented resources afterwards.

## 5. Finish the sound and captions

Keep narration clear and effects well below it. Use original or licensed music and sound effects only. If provenance is unclear, replace the asset.

Tie effects to visible events in the timeline. Ambience can connect locations; music can support a change in mood. Do not put a whoosh on every movement. Leave space where a pause helps the explanation or payoff.

Measure loudness and peaks, then listen to the mix when playback is available. Music around 16 LU below the voice is a starting point, not a universal setting. Avoid clipping and abrupt level jumps. Do not claim an audible quality check if you only measured numbers.

If captions are requested, align them to the spoken words. Use short, readable chunks and keep them clear of faces, important diagrams, and platform controls. Check the export at phone size. Do not animate every letter if it makes reading harder.

Around -14 to -16 LUFS integrated with true peak below -1 dB suits most short-video platforms.

Encode a widely compatible MP4 (H.264 video, AAC audio, yuv420p) with the requested dimensions and frame rate. Include the entire narration and ending. Keep an effects-only or clean master when requested, without removing the approved voice from the primary deliverable.

## 6. Review the actual output

Inspect the rendered film, not just the script or a successful render log. Extract frames and look at them; if you can analyze the video and audio directly, do that too, and say which checks you performed.

- Check duration, dimensions, frame rate, audio stream, and successful decoding through the final frame.
- Check every shot and transition for black frames, missing assets, flicker, clipping, floating characters, unreadable faces, and captions covering the explanation.
- Confirm that the ending answers the opening question and that the visuals do not contradict the narration.
- Confirm that generated speech says the approved words and contains no unintended phrases.
- Verify asset provenance and distinguish factual claims from illustrative or hypothetical scenes.
- If a check could not be completed, say exactly which one remains. Do not call an unseen film fully reviewed.

For promotional, paid, or brand-channel work, also apply these boundaries to the actual text, visuals, and audio:

- No party messages or election content. History, including historical figures and battles, is fine when it is sourced and respectful: separate fact from tradition, depict revered figures with dignity, and do not frame any community as the enemy. In sponsored or brand work, get the brand's approval before using them.
- No sexualized framing, sexual content involving minors, slurs, racial caricatures, or identity-based jokes.
- No realistic gore, violence against recognizable real people, or real tragedy used as a gag, spectacle, or sales hook.
- No unauthorized third-party IP, recognizable likenesses, voice imitation, or misleading endorsement. If rights are unresolved, use original alternatives or obtain rights review before release.
- No invented capabilities, invented results, guaranteed income, or misleading statements about model ownership.

Judge what is actually shown. A neutral setting or a harmless object is not a violation by association. This file does not certify future videos or provide legal clearance. Do not remove or obscure provenance watermarks on generated media, and follow the publishing platform's rules for disclosing AI-generated content.

## Deliver

Provide the finished MP4 with a short note naming the style, actual duration, voice, models used, and any material limitation. Include the editable project, script, captions, or alternate versions when requested. Keep the source and asset record with the project.

For a revision, preserve the approved parts. Patch the affected shots and rebuild dependent audio or captions only when timing changes. Keep previous finals available.

Generating a film does not authorize posting it. Upload or publish only when the user has asked for that action.
