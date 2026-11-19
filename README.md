<img src="assets/logo.png" alt="Composio Find Creators logo" width="96">

# Composio Find Creators

Composio Find Creators gives Claude live public data from Instagram, TikTok, YouTube, X, Threads, Facebook, Reddit and LinkedIn, plus the Meta, TikTok and Google ad libraries. Look up any public creator or brand's profile and recent posts, work out average views and engagement, read what was said in a video, see how an audience reacts in the comments, search posts by topic, find a creator's accounts on other platforms, and see which ads a brand is running. Good for influencer vetting, competitor tracking and content research.

Sign in with your Composio account; no social media logins are needed. It runs on Composio Instant tools, so lookups are paid from your Composio wallet. It reads public data only and can't post, message or see private accounts.

## What it can do

- Profiles and recent posts on Instagram, TikTok, YouTube, X, Threads, Facebook and LinkedIn
- Views and engagement for any public post, reel or video
- Transcripts of YouTube, TikTok, Instagram and X videos
- Comments on Instagram, Facebook and Reddit posts
- Search YouTube, Reddit, Threads and LinkedIn posts
- Ads from the Meta, TikTok and Google ad libraries
- Find a creator's accounts on other platforms

## Install

**Claude (web, desktop, Cowork):** once the plugin is listed, add it from Customize > Plugins in Claude. To try it before then, download this repository as a zip and upload it from Customize > Plugins > Add > Upload plugin.

**Claude Code:**

```
/plugin install composio-find-creators --marketplace composio-community/composio-find-creators
```

Then connect the server: in Claude, open the plugin's **Connectors** tab and connect `composio-find-creators`; in Claude Code, run `/mcp` and authenticate `composio-find-creators`. Either way, you sign in with your Composio account. No ScrapeCreators account or API key is needed.

## Try asking

- "How many followers does National Geographic have on Instagram?"
- "Compare MrBeast's followers on YouTube, TikTok, Instagram and X"
- "Which running-shoe ads are running on Facebook and Instagram right now?"

## What's inside

| Skill | When Claude uses it |
|---|---|
| `social-research` | Use Composio Find Creators to look up public creators, brands and posts on Instagram, TikTok, YouTube, X, Threads, Facebook, Reddit and LinkedIn (profile stats, recent posts and engagement, video transcripts, comments, topic searches, a creator's other accounts) and ads in the Meta, TikTok and Google ad libraries. |

The plugin adds one remote MCP server, `composio-find-creators`, at `https://connect.composio.dev/mcp/scrapecreators` (Composio Connect), and the skill tells Claude which of its tools to use and how. It runs no local code and installs no packages.

## Data and cost

- **What is sent:** the details of each lookup Claude makes, such as a search query, a place, a handle or a URL, go to Composio, which calls the ScrapeCreators API with Composio's credentials and returns the result to Claude. The plugin doesn't read your files, chat history or memory.
- **Sign-in:** OAuth with your Composio account.
- **Cost:** lookups run on Composio Instant tools and are paid from your Composio wallet.

## Privacy, terms and support

- Privacy policy: https://composio.dev/privacy
- Terms of service: https://composio.dev/terms
- Support: https://composio.dev/support
- Security reports: see [SECURITY.md](SECURITY.md)

## License

[MIT](LICENSE)
