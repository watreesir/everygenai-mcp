# Everygen AI Studio MCP connector

Create videos, images and music from a chat with Claude. This is the remote MCP
server for [Everygen AI Studio](https://everygenai.io/mcp). It uses your own
everygenai.io account and credits.

**Connector URL**

```
https://everygenai.io/api/mcp
```

Sign-in uses OAuth with your everygenai.io account. No API key is needed.

> Everygen AI Studio at everygenai.io is an independent service. It is not
> affiliated with everygen.ai or Viewmax LLC. Their connector uses their
> accounts; this one uses everygenai.io accounts.

## Connect

### Claude (web and desktop)

1. Open **Settings → Connectors → Add custom connector**.
2. Name it `Everygen AI Studio` and paste the connector URL above.
3. Click **Connect** and sign in with your everygenai.io account.
4. In a new chat, ask: *"Check my Everygen AI Studio balance."*

### ChatGPT (web, Plus plan or higher)

1. Turn on **Developer mode** in **Settings → Security and login**
   (workspace accounts: **Settings → Apps → Advanced settings**).
2. Open **Plugins**, choose **+ → Add custom MCP server**, name it
   `Everygen AI Studio`, set sign-in to **OAuth**, paste the connector URL and
   choose **Create**.
3. Sign in with your everygenai.io account and choose **Allow**.
4. In a new chat, type `@Everygen AI Studio` and ask it to check your balance.

Full guide: [everygenai.io/mcp/chatgpt](https://everygenai.io/mcp/chatgpt)

### Claude Code

```bash
claude mcp add --transport http everygenai https://everygenai.io/api/mcp
```

Then run `/mcp` inside Claude Code and choose **Authenticate**.

### Codex

```bash
codex mcp add everygenai --url https://everygenai.io/api/mcp
codex mcp login everygenai
codex mcp list
```

The Codex CLI, IDE extension and desktop app share this setup. Full guide:
[everygenai.io/mcp/codex](https://everygenai.io/mcp/codex)

More platforms will be listed here once they have been tested end to end.

Developer reference: [everygenai.io/developers](https://everygenai.io/developers)

## Tools

| Tool | What it does |
| --- | --- |
| `list_models` | Lists the video, image and music models with their options |
| `estimate_cost` | Quotes the credit price of a creation before it starts |
| `get_credit_balance` | Shows the credits you can spend through the connector |
| `generate_video` | Starts a video from a text prompt |
| `generate_image` | Starts an image from a text prompt |
| `generate_music` | Starts a music track from a text prompt |
| `get_generation` | Checks a creation and returns its result links |
| `list_generations` | Lists your recent creations |

Claude quotes the price and asks before every creation. Results are also saved
to **My Assets** on everygenai.io.

## Credits

- Each creation costs the same credits as on the website. There is no
  connector fee.
- Every account can make one free trial image through the connector.
- After that, the connector spends purchased or membership credits. See
  [pricing](https://everygenai.io/pricing).

## Prompts to try

- *"Make my free trial image: an orange cat on a sunny windowsill."*
- *"Make a 5-second cinematic shot of a lighthouse at dusk, 16:9."*
- *"Write and generate a 30-second lo-fi track for a study video."*

More ideas: [everygenai.io/mcp](https://everygenai.io/mcp).

## Privacy and support

- The connector only acts on the account you sign in with. Sign-in tokens
  expire within an hour; remove the connector in your client to revoke access.
- Prompts and results are handled under the site's
  [privacy policy](https://everygenai.io/privacy).
- Questions or problems: support@everygenai.io

This repository contains documentation only.
