---
name: film-references
description: Find reference shots from real films with filmstills. Use when the user wants film stills, movie references, shots with a certain look, light, framing or color, the film and moment where a line is spoken, shots similar to an image, the look of a film, a moodboard, a shot list or storyboard references for a script, scene, music video or ad, visual references for an AI image or video prompt, or short clips of film shots for a rough cut.
license: MIT
compatibility: Needs the filmstills MCP server (https://filmstills.io/mcp, sign-in with OAuth). Cutting clips together needs a shell with curl and ffmpeg.
---

# Film references with filmstills

filmstills searches single frames of real films, live action and animation. This skill uses the tools of its MCP server: `search_stills`, `search_by_image`, `search_dialogue`, `similar_stills`, `film_stills`, `get_still`, `get_clips`, `save_stills`, `list_saved`, `remove_saved`, `my_limits`, `send_feedback`. Your client may show them with a prefix.

## If the tools are missing

The server is not connected, or the user has not signed in. Say so and give the step for their app. Do not make up shots, films or timecodes instead.

- **Claude (web, desktop, mobile):** open [filmstills in the directory](https://claude.ai/plugins/id/plugin_01DWNJg9XhGNDm9NqqbySSK2), add it, connect and log in.
- **Claude Code:** with the filmstills plugin, run `/mcp`, choose filmstills and log in. With this skill alone, first run `claude mcp add --transport http filmstills https://filmstills.io/mcp` in a terminal and start a new session, then do the same.
- **Other apps:** add `https://filmstills.io/mcp` as a remote MCP server with OAuth. Steps: https://filmstills.io/api?utm_source=claude-skill

A free account is enough to start.

## Pick the tool

| The user has | Call |
|---|---|
| An idea, a scene, a look | `search_stills` with `q` |
| A public link to an image | `search_by_image` with `url` |
| An image in the chat, with no link | Look at it, describe it in words, then `search_stills` |
| A line of dialogue | `search_dialogue` with `q`: a few exact words in English; `film` to stay in one film |
| A shot they like from a result | `similar_stills` with its `id`: shots from other films |
| A question who is in a shot | `get_still` with its `id` and `names: true`: the actor and the character of each face. Names have a daily limit; `faces: true` gives only where the faces are, without the limit |
| A film whose look they want | `film_stills` with `film`, the slug: `blade-runner-2049-2017` |

## Describe one frame

The search sees one still at a time. Write `q` in English, whatever language the user speaks, and name what is visible: who, what objects, where, light, framing. One line, up to 200 characters.

- Turn plot, feeling, motion and sound into something a camera sees. "She realizes he lied" → `close-up of a woman staring past the camera, half her face in shadow`. "A tense chase" → `man running down a narrow alley at night, seen from behind, wet asphalt`.
- Three to five strong details are better than ten.
- A film title goes in `film`, not in `q`. `film` takes a slug: from any result, or the title in lowercase with hyphens, no punctuation, and the year: `mad-max-fury-road-2015`. If the server does not know it, use the closest slug it suggests; with no suggestion, tell the user the film may not be in the catalog.

## Filters

Start without filters and put the look in `q`. Add one when the user asks for exactly that: `shot`, `light`, `color`, `aspect`, `kind`, `decade`, `film`.

- `shot` is guessed from the size of faces. An extreme close-up, a profile or a detail is often marked `wide`, so for those write the framing in `q` and leave `shot` out.
- `light: low_key` means a dark frame overall. A night scene full of neon is often `normal`: write "at night" in `q` instead.
- `color` takes one color or two with a comma, and then the shot has both: `teal,orange`. For a mood such as "cold colors" or "pastel", use words in `q`.
- `light: low_key` is not the same as hard or side light: those also go in `q`.
- `faces` drops every other frame. Set it only when the user says how many people are in the shot.
- `actor` keeps only shots where this actor is named, in `search_stills` and `film_stills`. Some plans do not have it: if the tool has no such parameter, do not promise it, search by words and check with `get_still` and `names: true`.
- `decade` is when the film came out, not when it is set.
- Few results? `filters_note` says which filter cost the most. Drop the ones the user did not ask for.

## Search, look, search again

1. For one idea, plan two or three different wordings: another subject, place or angle, not synonyms. For a script with many beats, one search per beat is enough to start. Send **no more than 3 searches at a time** (all four search tools count: `search_stills`, `search_by_image`, `similar_stills`, `search_dialogue`), wait for them, then send the next group. More at once can be refused with `too_many_at_once`. The default `limit` of 12 is right for most searches.
2. Look at the contact sheet, the one image that comes with each result, numbered as `n`. The order shows how close a frame is to the words, not how good it is. Choose by eye. `get_still` shows one shot closer.
3. Nothing fits? Reword, drop a filter, or take the next page: the same `search_stills` call with `cursor` set to `next_cursor` from the result. Found one good shot? `similar_stills` on it often beats another wording.
4. Recommend only shots you have looked at. If the results are weak, say so.

Each call counts against the user's plan. Stop when you have what was asked for; with no number given, 4 to 8 good shots are enough.

## Show the result

For each shot: film, year, timecode, cinematographer if known, the `url`, and a few words on why it fits. Keep `url` in anything the user will store; thumbnail and preview links expire.

## Dialogue

- The same line can be in several films. Show the one the user means; if that is unclear, show the candidates and ask before ordering a clip.
- `frame` with `placeholder: true` is a card with the timecode, not a shot: its id works in no other tool. Give the film and the time of the line, and say there is no clip.

## Moodboard or shot list

1. Read the script or brief and split it into beats. One beat is one frame you could draw. Ask only if the look is open and the answer would change the search; otherwise choose and say what you chose.
2. Write one frame description per beat. Keep the shared look (palette, light, era) the same in all of them.
3. Search in groups of 3, one beat per search, and reword only the beats that found nothing. Choose one or two shots per beat, and not all from one film unless the user wants that film.
4. **Moodboard:** group shots by what they give: light, color, framing, place. **Shot list:** a table with beat, shot size and angle, light, reference (film, year, timecode, link), what to take from it.
5. Name the beats where you found nothing good.

## AI image or video prompt

Find the shot first, then write the prompt from what you see in it: subject, framing and angle, lens feel, light direction and quality, palette, texture. Put the user's own characters and place in it, not the film's. Motion is not searchable, so add camera and subject movement yourself. Give the prompt together with the link to the reference.

## Clips and downloads: last

Choose first, order after. If the user asked for a clip of one clear shot or line, order it at once. `preview_url` is already a free silent loop of the whole shot, so do not order clips to see how a shot moves.

- `get_clips`: `ids` of the shots the user chose, up to 10 per call. For a spoken line also pass `lines` with `id` (the shot, `frame.id`) and the line's own `time` and `end`, not the times inside `frame`. If some are `queued` or `running`, call again with the same arguments in about a minute; that is not counted again.
- `get_still` with `width` 960, 1280 or 1920 gives a download link and counts as a download. Without `width` it does not.
- Both kinds of links work for 1 hour.
- Before a big batch, check `my_limits`.

If you can run commands and the user wants the clips cut together, read [references/cut-clips.md](references/cut-clips.md). Otherwise give the links.

## Saving

Call `save_stills` or `remove_saved` only when the user asks. "Make a moodboard" is not a request to save; offer it in one line at the end. `save_stills` takes up to 20 ids and a `folder` name.

Film stills and clips belong to their rights holders. Use them as references; do not tell the user they are free to publish.
