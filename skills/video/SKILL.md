# Videos

Promo, tutorial, animation, film.

- Format: `.mp4` (H.264 + AAC), 1080p at most, light enough for a phone.
- Chain: a short scenario → shots (images, animated text, captures) → assembly with `ffmpeg` → a voice-over if she asks for one.
- A long render: schedule a regular check (see « Long work » in `skills/instructions/SKILL.md`); what is already rendered is kept.
- Look at images taken from the video and check the duration and the sound before publishing.
- Publish with the tag `video-…`, following `skills/release/SKILL.md`.

## Who can follow this skill

Making a video needs `ffmpeg`, a headless browser and often several hours of computing. Only a session that can run programs (Claude, a cloud session) can follow it. A session of one of the other engines runs no
program: it says so at once, and offers instead the scenario, the brief and the animated pages (`video.html`) ready to be rendered by a session that can.

## The quality

Her request says the quality; without a word of quality, use **standard** (« moyen »). The tools (`skills/kit/video-kit`, the registers of music, sequences and free 3D models) are in the reference repository:
https://github.com/theodoreyong9/aiwa-app/tree/main/skills/kit

- **Simple**: short and quick, a few minutes. Animated text pages, a generated rhythm, no voice.
- **Standard**: the full standard: animated pages, a real music, a short voice.
- **Extra**: the standard, and cinematic: ideas from real campaigns, real-looking shots from a catalogue, a graded look. Very long to produce.
- **Max**: the extra, and a real staging. Very long to produce.

Below, `<owner>/<repository>` is the repository of the session, and « her creation » is what the video is about.

## How to work, whatever the quality

- Do EVERYTHING in one go, without stopping. Ask her NOTHING during the video: decide alone and write the assumptions in `brief.md`.
- The time it takes is NEVER a reason to shorten, to skip a step or to stop before the final render.
- After EACH finished step, commit and push what it produced (on the working branch, as `skills/instructions/SKILL.md` says), so that Aiwa can show where the work is.
- Invent no statistic, no testimonial, no result: everything shown comes from what she gave or from what is seen in her creation.
- A video is NOT a slideshow: no capture stays still in the middle with a title above it. Each shot moves: animated text, captures in close-up, a slow zoom or pan, a real page that scrolls, elements that enter and
  leave on the tempo. A change every 1.5 to 3 seconds, one single art direction. When there is little material (a nearly empty page), make material from what the creation does: animate it, zoom it, isolate a
  detail, make a graphic of it; never stretch emptiness.
- `video-kit check` reports `slideshow` when the image moves too little: redo the shot concerned.
- Say what is provisional (a synthetic voice, a generated music).
- If Chromium, ffmpeg, Node or access to GitHub is missing, set them up instead of stopping (`apt-get install -y ffmpeg espeak-ng`, `npx playwright install chromium`, `sh skills/kit/video-kit/src/voice-setup.sh`
  for the natural voice of a voice-over, the GitHub API with the token of the environment).
- Add once `.github/workflows/aiwa-video.yml` with exactly this content (it runs at every push that touches `docs/`: it lists the steps done and checks each MP4):

```
name: aiwa-video
on:
  push:
    paths: ['docs/**']
  workflow_dispatch:
jobs:
  stages:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - name: Etapes
        run: |
          for d in docs/videos/*/; do [ -d "$d" ] || continue; echo "$d"; for f in facts.md brief.md style.md script.md critique.md video.html; do
            if [ -e "$d$f" ]; then echo "fait : $f"; else echo "a faire : $f"; fi
          done; done
      - name: Controle des films
        run: |
          sudo apt-get install -y -qq ffmpeg > /dev/null
          for v in docs/videos/*.mp4 docs/*.mp4; do [ -e "$v" ] || continue; ffprobe -v error -show_entries format=duration -of csv=p=0 "$v" || exit 1; done
```

## Delivering

- End with the direct link to each video file (`https://github.com/<owner>/<repository>/releases/download/video-<name>-<YYYYMMDD>/<name>-9x16.mp4`), so that she finds it.
- Put each video in a GitHub release of `<owner>/<repository>`, with the tag `video-<name>-<YYYYMMDD>` (see `skills/release/SKILL.md`; a release accepts files up to 2 GB and does not grow the history of the repository):
  `gh release create video-<name>-<YYYYMMDD> <file> --title "<a short sentence>" --notes ""`.
  If `gh` does not work in the session, put the file in `docs/videos/` (GitHub refuses a file above 100 MB: re-encode it lighter).
- The files of the steps and the report of the checks stay under `docs/videos/<name>/` in the repository (small text files).
- Then tell her in one sentence what is done, and which quality was applied.

## Simple quality

- Write `brief.md` (the audience, ONE message, the call to action) and `script.md` (6 to 10 shots, the text shown on the screen).
- Then `video.html`, from https://raw.githubusercontent.com/theodoreyong9/aiwa-app/main/skills/kit/video-kit/template/cinematic.html: animated pages, with text that enters and leaves, captures of her creation in
  close-up, a change every 2 to 3 seconds. The rhythm is generated (`beat.py`, no search for a music), WITHOUT a synthetic voice or a voice-over: the text on the screen carries the message.
- Assemble with `video-kit assemble`, check with `video-kit check` and fix ONCE what it reports.
- No search for campaigns, no 3D shots, no catalogue, no critique in several rounds.
- Tell her it is the simple quality, and what is provisional (the generated rhythm, no voice).

## Standard quality (the reference)

The standard, without catalogue shots and without 3D: animated pages, a real music, a short voice.

When she asks for a promotional video of her creation, read first https://raw.githubusercontent.com/theodoreyong9/aiwa-app/main/skills/video/PROMO-VIDEO.md (the standard) and follow its steps IN ORDER, writing each in a
file under `docs/videos/<name>/` and reading the previous one again before the next:

0. **The facts** (`facts.md`): what is true, what her creation shows and does, the real captures.
1. **The brief** (`brief.md`): the audience, ONE message, the tone, the art direction taken from her creation, the call to action. Before the script, read
   https://raw.githubusercontent.com/theodoreyong9/aiwa-app/main/skills/kit/video-kit/STYLE.md (one single visual language per film, a different and evolving camera move on each page, short sentences, an end on
   the name). Then the strategy of section 0 of the director's guide: the context, the true tension, 6 to 10 ideas written down from which the best is chosen saying why the others lose, one single proposal, a
   pre-mortem of three risks, and `style.md` (the style sheet of the WHOLE film: palette, typography, movements, sound identity, grade).
2. **The script** (`script.md`): a hook in the first 2 seconds, tension, reveal, proof, call to action, the text of the voice-over with its seconds, and the table of the scenes (role in the story, wanted emotion,
   proof shown, duration, tool; a scene without a role is cut). BEFORE the script, read https://raw.githubusercontent.com/theodoreyong9/aiwa-app/main/skills/video/SCRIPT-CRAFT.md: write the story in five lines (a
   person, a desire, an obstacle, a turn, a result shown), then submit `script.md` ALONE to a fresh agent and write its questions, answers and notes in `critique-script.md`. Under 4 on the story, the precision,
   the turn, the economy or the end: rewrite, three rounds at most, BEFORE any render.
3. **The plan of the shots** (`video.html`, from `skills/kit/video-kit/template/cinematic.html`): one shot per beat of the script, with its movement, its transition and its sound. BEFORE the plan, read
   https://raw.githubusercontent.com/theodoreyong9/aiwa-app/main/skills/video/VISUAL-GRAMMAR.md and write `grammar.md` (the metaphor, the distribution of the elements with their meaning, the contacts between
   elements, a hero set, the check against the catalogue).
4. **The sound**: a real strong music that carries the rhythm, and a short punchy voice over it, only on the strong beats. BEFORE the sound, read
   https://raw.githubusercontent.com/theodoreyong9/aiwa-app/main/skills/video/SOUND-DESIGN.md and write `sound.md` (one ambience, a role for the music and two or three effects per scene, one silence). Search the
   music in the register: `node skills/kit/music-research/src/cli.js search "<the wanted ambience>" --bpm=100-130 --energy=4 --credit=ok` from the cloned reference repository (otherwise
   `MR_CATALOG_URL=https://raw.githubusercontent.com/theodoreyong9/aiwa-app/main/skills/kit/music-research/catalog/tracks.jsonl`), `--credit=none` for a music without a credit to show. Listen to or compare 2 or
   3 candidates, download ONLY the one that is kept (`music-research fetch <id> music.mp3`), place the cuts and the phrases on its strong beats, assemble with `video-kit assemble ... --audio=music.mp3
   --voice=vo.wav --duck=light`, and write in `brief.md` the title, the author, the licence and the source. If the register gives a credit, show it very small in the video or give it to her for the description.
   If the source cannot be reached or nothing fits, take the generated rhythm (`beat.py`) and say so. Measure the result with `node skills/kit/video-kit/src/cli.js check`, then
   `python3 skills/kit/video-kit/src/sound-check.py film.mp4 --cuts=frames/cuts.json`. The session cannot listen: it says so and asks her to listen once.
5. **A small preview.**
6. **The critique**, shot by shot, then the whole film at one glance: arc, coherence, energy, voice, end, section 9 of the guide. It is done on the contact sheet (at least 8 images taken at regular intervals), like
   a demanding art director who has not seen the code: score from 1 to 5 the hook, the clarity of the message, the rhythm, the movement of each shot, the legibility, the art direction, the sound, the honesty
   (nothing invented) and the call to action. Fix everything under 4 and redo the preview, one round only. With a sub-agent tool, give the critique to a fresh agent that sees only the images and the brief. Give
   her the final scores as they are.
7. **The final render.**

The tools are in https://raw.githubusercontent.com/theodoreyong9/aiwa-app/main/skills/kit/video-kit/ (Chromium image by image, ffmpeg, `capture`, `beat.py`, `voice.py`, `analyze.py` to read a film one has the right
to read, automatic check).

When she gives only documents and no scenario: read `https://raw.githubusercontent.com/theodoreyong9/aiwa-app/main/skills/kit/video-kit/conductor/FROM_DOCUMENTS.md` up to step 5 (notes, brief, `story.json`), and
run `node skills/kit/video-kit/conductor/outline.mjs story.json --docs=<folder> --seconds=<duration>` to check that every sentence rests on a passage of her documents (copied word for word) and fits in the
duration. No catalogue sequences at this level: the animated pages carry the shots.

## Extra quality: what is added to the standard, or replaces it

Everything of the standard holds, and:

- **Before starting, warn her in one sentence, in the first answer**: the extra quality takes very long (several hours, the 3D shots and the renders being slow), and she can replace it by the standard or the simple
  quality if she is in a hurry. Then work without waiting for her answer, and give her the progress at each finished step.
- **Stage 1**: read also https://raw.githubusercontent.com/theodoreyong9/aiwa-app/main/skills/video/DIRECTOR-PLAYBOOK.md (the rules of the craft and the critique sheet), and look for ideas in real campaigns:
  `node skills/kit/video-research/src/cli.js research "<her request>"` from the cloned reference repository (otherwise
  `VR_CATALOG_URL=https://raw.githubusercontent.com/theodoreyong9/aiwa-app/main/skills/kit/video-research/catalog/campaigns.jsonl`). Take 2 or 3 and quote them in `brief.md` (title, link, what is kept from
  them), copying nothing.
- **Stage 3**: this is where the register of objects, lights and textures (`asset-research`, below) is consulted for each scene made real, and where the choice of each scene is written in `script.md`: page, 3D,
  footage or generated.
- **A shot that must look REAL** (an object, a place, a material, a light, a person): read https://raw.githubusercontent.com/theodoreyong9/aiwa-app/main/skills/kit/video-kit/shots/README.md. Start from a base taken
  from a catalogue (`node skills/kit/asset-research/src/cli.js search "…"`: free 3D models, HDRI lights and textures, download only what is kept), TRANSFORMED for the film (a Blender script written for this shot with
  the functions of `skills/kit/video-kit/shots/blender/kit.py`; `sh skills/kit/video-kit/src/shots-setup.sh` first; look at ONE image before rendering everything), or made from scratch if nothing exists. Then
  `video-kit transform` gives the same look to all shots, whatever their origin. A real free sequence receives our elements over it (`track.py`, `render --transparent`). A photographic person or place needs a
  real sequence or her own video generator (write the prompts with `video-kit shotlist`); if that is not possible, replace it by a 3D or drawn scene and say so; ask her nothing.
- Ask the question for EVERY scene of the script, not for one only: what real thing would make it stronger, and does the time allow it? A device becomes a 3D device with the interface on its screen (`kit.phone`
  and a page rendered alone, `?screen=`), a place or a planet a lit sphere, an object the object of the catalogue; a diagram, a figure or a sentence stays on the page, noted in `script.md` with the reason.
- A single `assemble --grade=cinematic --bloom=0.15 --vignette=0.25` gives the same look to the whole film (look at images before and after: a grade too strong changes the identity).
- Count the time (a 3D image takes 10 to 25 s, 4 s of 3D make about ten minutes) before promising. Lay the clips with `assemble --clips`.
- Do not make a standard scene reused from one film to the next.
- A shot that is drawn, rendered in 3D or generated is never presented as a recording: say in the report which is which, and keep the source and the licence of what is taken from a catalogue.
- The critique (stage 6) goes up to three rounds instead of one.
- With only documents and no scenario, follow `https://raw.githubusercontent.com/theodoreyong9/aiwa-app/main/skills/kit/video-kit/conductor/FROM_DOCUMENTS.md` in full. Write the notes, the brief and `story.json`;
  `outline.mjs` refuses any sentence without a source passage of her documents, chooses the places (an index of sequences, never the same one twice in a row) and the transitions by ambience; then
  `sh skills/kit/video-kit/conductor/make-film.sh film.json <working folder> [music.wav]` makes the plan, the render, the voice, the sound and the assembly. A missing clip is reported with the exact elements to
  give to the `Footage` workflow (fetch mode): run it, put the clip, run again; replace it by nothing else. Look at the contact sheet before telling her it is finished.
- For the ambience scenes that nothing else can make, see « Generated shots » below.

## Max quality: what is added to the extra

Everything of the extra holds, with a real staging; very long to produce, several hours, nothing is skipped. Before starting, warn her in one sentence: the max quality takes very long (the 3D renders are slow),
and she can replace it by extra, standard or simple if she is in a hurry; then work without waiting for her answer and give her the progress at each step. The requirements of the MAX quality:

1. **A SCENE, not an object.** At least half of the shots take place in a real place in 3D (a set, an HDRI light and materials taken from the catalogue, a moving camera, depth of field). Read the section
   « Make it a scene, not an object » of https://raw.githubusercontent.com/theodoreyong9/aiwa-app/main/skills/kit/video-kit/shots/README.md, and build these shots from
   `skills/kit/video-kit/shots/blender/examples/desk.py` as a starting point.
2. **Different films for different people.** In the catalogue, never take the first result: keep the first 8 of each search and draw one at random with a seed (`date +%s` mixed with the name of her creation);
   also draw the palette, the pairing of fonts and the family of camera moves, and write the seed and the draws in `brief.md`.
3. **ONE visual language** from beginning to end (never a page in one style and the next in another); two languages mix only inside one scene when one serves the other.
4. **A designed sound**: `skills/kit/video-kit/src/sfx.py` (breaths, pizzicati, pings, room noise, rise, impact), the natural voice (`sh skills/kit/video-kit/src/voice-setup.sh`) lowered under the music, one
   single grade (`--grade=cinematic --bloom --grain --vignette`).
5. **A critique in several rounds** on a sheet of one image per second, given to a fresh sub-agent, and a film that ends on the name of her creation, never on an overview.

## Generated shots (extra and max qualities)

For an ambience scene that no tool of the kit can make (a crowd, a street at dusk, a light, a face), try first an open generator hosted free on Hugging Face (a ZeroGPU « Space » that runs Wan 2.2 or LTX-Video),
before asking her for clips from a paid generator:
`python3 video-kit/src/hf-clip.py "<prompt of the shot>" aiwa-videos/clips/<id>.mp4 --space <owner/name> [--api-name /generate] [--arg key=value …]`. Read first what the Space asks (`--show-api`): Spaces change
and their parameters differ, nothing is fixed. Install `python3 -m pip install gradio_client` if needed. LTX-Video is much faster than Wan 2.2: it uses less quota.

Warn her BEFORE starting, in one sentence: without a Hugging Face key, the free computing is a few minutes a day, which makes only a few shots (the quota is computing time, not video), and it renews the next day.
If she has no key, tell her to create a free token on huggingface.co/settings/tokens and to give it (variable `HF_TOKEN`): a free account gives more minutes a day, a subscription far more. If the script answers
that the quota is reached (code 3), do not insist: keep what exists, finish the film with the shots already obtained and the cinematic engine, and tell her which shots are missing.

These shots are generated illustrations: say so in `brief.md` and in the report (the Space, the model, the prompt), never as real footage, and never generate the face of a real person. If the Space is
unavailable or the queue is too long, go on without waiting.
