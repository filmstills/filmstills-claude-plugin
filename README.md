# filmstills plugin for Claude

Reference shots from real films, in a conversation with Claude: describe a shot, show an image or quote a line, and get stills with the film, year, timecode and cinematographer. Then turn them into a moodboard, a shot list or an AI video prompt, and get short clips of the shots you pick.

The plugin has two parts:

- **The [filmstills](https://filmstills.io/?utm_source=claude-plugin) MCP server**, `https://filmstills.io/mcp`. It is hosted by filmstills; you sign in with OAuth, no API key.
- **A skill, `film-references`**, that teaches Claude to search well: describe what one frame shows, look at the results before choosing, and order clips last.

## Install

### Claude Code

```
/plugin marketplace add filmstills/filmstills-claude-plugin
/plugin install filmstills@filmstills
```

Then run `/mcp`, choose filmstills and log in.

### Claude on the web and desktop

Open [your plugins](https://claude.ai/customize/plugins/yours), choose **Add > Add marketplace** and paste `https://github.com/filmstills/filmstills-claude-plugin`. Add the plugin, then connect filmstills under **Connectors** on its page and log in.

Only need the tools, without the skill? Add the [filmstills connector](https://claude.ai/plugins/id/plugin_01DWNJg9XhGNDm9NqqbySSK2).

### Only the skill, for Claude Code, Cursor, Codex and other agents

```bash
npx skills add filmstills/filmstills-claude-plugin
```

The skill needs the MCP server: add `https://filmstills.io/mcp` to your app as a remote MCP server. In Claude Code:

```bash
claude mcp add --transport http filmstills https://filmstills.io/mcp
```

Then start a new session, run `/mcp` and log in.

Steps for other apps are on [filmstills.io/api](https://filmstills.io/api?utm_source=claude-plugin).

## Try it

- *Find film references for a lonely night diner: neon, rain on the window, one person inside.*
- *Here is my scene. Make a shot list with a film reference for every beat.*
- *In which film do they say "You're gonna need a bigger boat"? Show me the shot.*
- *What does Blade Runner 2049 look like: shot length, aspect ratio, best shots?*
- *Find more shots like the second one, but from the 1970s.*
- *Write a video prompt with the light and framing of this shot.*
- *Get clips of the three shots I picked and cut them together.* (in Claude Code, needs ffmpeg)

Claude uses the skill by itself when a request fits. In Claude Code you can also call it: `/filmstills:film-references`.

## What is sent where

The plugin runs no code of its own: no hooks, no scripts that start by themselves, no local server.

- Claude sends filmstills.io only what a tool needs: the search text, filters, shot ids, a film name, or a link to your reference image, which filmstills.io then downloads to compare. Your script and the rest of the conversation are not sent, but a search describes a shot from them in a few words.
- filmstills.io keeps your account email, your searches and the shots you open, download or save. See the [privacy policy](https://filmstills.io/privacy).
- Saved shots change only when you ask. Feedback to the filmstills team is sent only after you see the text and agree.
- When you ask for a rough cut in Claude Code, Claude downloads the clips from filmstills.io with `curl` and runs `ffmpeg` on your computer.

## Limits

There is a free plan. Searches, downloads and clips count against [your plan](https://filmstills.io/pricing?utm_source=claude-plugin); up to 3 searches run at a time.

## Other ways in

- [filmstills for Python](https://github.com/filmstills/filmstills-python), [JavaScript and TypeScript](https://github.com/filmstills/filmstills-js), [PHP and Laravel](https://github.com/filmstills/filmstills-php)
- [MCP server and REST API](https://filmstills.io/api?utm_source=claude-plugin) for other assistants and your own code

Questions and bugs: [open an issue](https://github.com/filmstills/filmstills-claude-plugin/issues) or write to support@filmstills.io.

## License

MIT, for this plugin. Film stills belong to their rights holders; see the [terms](https://filmstills.io/terms).
