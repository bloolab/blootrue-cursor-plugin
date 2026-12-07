# BlooTrue Reviews for Cursor

Show your real reviews from Google and 20+ other platforms on any website. This plugin connects Cursor to your BlooTrue account and teaches the agent to add your reviews widget to a project the right way.

## What's inside

| Piece | What it does |
|---|---|
| `mcp.json` | The BlooTrue MCP server, `https://api.blootrue.com/mcp`. You sign in to BlooTrue in the browser the first time it is used (OAuth). |
| `skills/add-blootrue-reviews-widget` | Finds your widget, picks the right code for your stack (Next.js, React, HTML, WordPress, Shopify and site builders), places it and checks the result. |

The server's tools:

- `list_my_widgets`: your widgets, their ids, and whether each is live on a site.
- `get_embed_code`: the exact embed code and install steps for your stack.
- `get_widget_status`: where a widget is live and how often it was viewed.
- `search_business`: find your business on Google.
- `create_widget`: make a Google reviews widget for it in your account, with the embed code.
- `configure_widget`: change a widget's style, theme, colour or name.
- `start_widget`: a link to make a widget on another review platform.
- `find_businesses`: find a local business and its reviews.

## Install

From the Cursor Marketplace, search for **BlooTrue**. Or add only the MCP server with the install link on [blootrue.com/docs/agents](https://www.blootrue.com/docs/agents).

You need a BlooTrue account with a published widget. The free plan works. If you have no widget yet, ask the agent and it gives you a link to make one.

## Try it

- "Add my BlooTrue reviews widget to the testimonials section."
- "Show my reviews above the footer on the home page."
- "On the contact page, add a 'What our customers say' heading and my BlooTrue widget under it."

## How the agent treats reviews

The widget loads and shows the reviews. The agent never writes, rewrites or copies review text, ratings or counts into your page, and never adds review markup by hand. It pastes the embed code exactly as BlooTrue gives it.

## Help

[blootrue.com/docs/agents](https://www.blootrue.com/docs/agents) or info@blootrue.com.

## License

MIT
