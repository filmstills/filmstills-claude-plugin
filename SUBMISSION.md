# Submission to the Claude directory

Text and answers for the form at [claude.ai/directory/manage](https://claude.ai/directory/manage), **Submit new → Plugin bundle**. Submit from the same Claude organization that holds the filmstills connector, so the two listings can be paired.

The name, descriptions and links are read from `.claude-plugin/plugin.json` and `README.md`: to change them, edit those files, push and validate again.

## Source

- **Repository:** `filmstills/filmstills-claude-plugin`
- **Plugin path:** leave empty, the plugin is at the root
- **Branch or tag:** leave empty, the default branch `main`

## Listing

- **Name:** filmstills
- **Short description:** Find reference shots from real films: by what is in the frame, by an image, by a line of dialogue. Build moodboards and shot lists, and get short clips of the shots you pick.
- **Long description:**

  > filmstills finds reference shots from real films, live action and animation. Describe a shot, give a link to an image or quote a line, and Claude shows matching stills with the film, year, timecode and cinematographer.
  >
  > The plugin joins the filmstills MCP server with a skill that teaches Claude to search like a picture researcher: turn a scene into frames a camera can see, use filters only when they help, look at the results before choosing, and order clips last. Ask for a moodboard, a shot list with a reference for every beat, or an AI video prompt based on how real films lit and framed a similar shot. In Claude Code, Claude can also download the clips you pick and cut them together with ffmpeg.
  >
  > For directors, cinematographers, editors, storyboard artists and anyone who writes prompts for AI image and video tools. Sign in with a free filmstills account; no API key.

- **Category, if asked:** Design
- **Website:** https://filmstills.io/api?utm_source=claude-plugin
- **Support:** support@filmstills.io
- **Privacy policy:** https://filmstills.io/privacy
- **Terms:** https://filmstills.io/terms

## Example prompts

1. Find film references for a lonely night diner: neon, rain on the window, one person inside.
2. Here is my scene. Make a shot list with a film reference for every beat.
3. In which film do they say "You're gonna need a bigger boat"? Show me the shot.
4. Build a moodboard for a paranoid 1970s spy thriller in cold colors.
5. Write a video prompt for an astronaut crossing a desert at sunset, based on how real films shot it.

## Data handling

- **Does the plugin read or store personal data?** The plugin itself stores nothing. The filmstills server it connects to keeps the account email, searches, and the shots the user opens, downloads and saves.
- **Does it send data to services other than its declared connectors?** No. The only service is the declared connector, `https://filmstills.io/mcp`. Clip and image download links are on filmstills.io too.
- **What is sent:** the arguments of a tool call: search text, filters, shot ids, a film name, or a link to a reference image. The conversation and the user's files are not sent.
- **How long is data kept?** Searches: 12 months, then without any link to the person. Usage counters, download records and the log of MCP calls: 12 months. Server logs: 14 days. A reference image and its link are not stored after the search. Full list: https://filmstills.io/privacy
- **Is it intended for people under 18?** No. It is a tool for film and video work; the minimum age for a filmstills account is 16.

## What the plugin runs

No hooks, no local server, no scripts, no packages. The skill is text. When the user asks to cut clips together, the skill tells Claude to run `curl` and `ffmpeg` on the user's computer, with the usual permission prompts.

## Test instructions for a reviewer

1. Add the plugin, connect filmstills and sign in with Google or an email link. A new account is free, with no card.
2. Ask: "Find film references for a lonely night diner: neon, rain on the window, one person inside." Expect the `film-references` skill, one to three `search_stills` calls and stills with links.
3. Ask: "More like the second one." Expect `similar_stills`.
4. Ask: "Where do they say 'You're gonna need a bigger boat'? Get me a clip of the line." Expect `search_dialogue`, then `get_clips` with `lines`.

## Next versions

Raise `version` in `.claude-plugin/plugin.json`, add a line to `CHANGELOG.md`, run `claude plugin validate --strict --profile directory .` and push to `main`. The directory picks up the new commit by itself.
