---
name: add-blootrue-reviews-widget
description: Add a BlooTrue reviews widget to a website or app (Next.js, React, plain HTML, WordPress or Shopify themes, and site builders) with the BlooTrue MCP server. Use when the user asks to add, embed or show their reviews, testimonials or a BlooTrue widget on a page.
---

# Add a BlooTrue reviews widget to a website

BlooTrue shows a business's real reviews from Google and 20+ other platforms in a widget that stays up to date. The widget loads the reviews itself. Your job is to put the embed code in the right place, exactly as the BlooTrue MCP server gives it.

## Rules

- Never invent, rewrite or summarise reviews, star ratings or review counts. Show them only through the widget.
- Do not copy review text from the widget into the page as your own content, and do not add review or rating markup (JSON-LD) by hand. The widget handles that where it applies.
- Paste the code from `get_embed_code` exactly as it is. On the free plan it includes a small credit link inside `<noscript>`. Leave it in.
- Load the loader script once per page, even with several widgets. Each widget is its own div.
- Never make up a widget id. An unknown id shows nothing.

## 1. Find the widget

Call `list_my_widgets`. The first BlooTrue call opens a BlooTrue sign-in in the browser. If the BlooTrue tools are not available, ask the user to turn on the BlooTrue MCP server in Cursor's MCP settings.

- One widget: use it.
- Several: use the one the user named. If they named none, show the names and ask which one.
- None, and they want Google reviews: call `search_business` with the business name and city (or a Google Maps link), show the matches, and when the user confirms theirs, call `create_widget` with its place_id and the `site_platform` from step 2. It makes the widget in their account and returns the embed code; go to step 3 with it.
- None, for another review platform: call `start_widget` and give the user the link it returns. They pick their business and publish there. Stop and ask them to come back when it is published, then start again at step 1.

## 2. Pick `site_platform` for the project

Look at the project, not at guesses:

| The project | `site_platform` |
|---|---|
| `next` in package.json | `nextjs` |
| React without Next.js (Vite, Create React App, Remix, Lovable, Bolt, v0, Replit) | `react` |
| A WordPress theme or plugin (style.css theme header, functions.php) | `wordpress` |
| A Shopify theme (.liquid files, config/settings_schema.json) | `shopify` |
| Plain HTML, or anything else that renders HTML | `html` |

If the site is built in Wix, Webflow, Squarespace, Framer, Google Sites or Canva, the code does not live in this project. Ask `get_embed_code` with that builder (`wix`, `webflow`, `squarespace`, `framer`, `google-sites`, `canva`) and give the user its steps to follow in the builder.

## 3. Get the code

Call `get_embed_code` with the `widget_id` from step 1 and the `site_platform` from step 2. It returns the code and the steps for that stack. Follow those steps. Notes for common stacks:

- `nextjs`: the `<Script>` goes once in `app/layout.tsx` inside `<body>`. If the project uses the Pages Router (a `pages/` folder and no `app/`), put the same `<Script>` in `pages/_app.tsx`. The div goes where the reviews should appear.
- `react`: add the `BlooTrueReviews` component it returns and render it where the reviews should appear.
- `html`: put the snippet where the reviews should appear. If the page already loads the BlooTrue loader script, add only the div.
- Vue, Svelte, Astro and other frameworks: ask for `html`. Put the div in the template where the reviews go, and load the script once in the layout, the way that framework loads a third-party script.

## 4. Place it

Put the widget where the user asked (for example the testimonials section, above the footer, or under a "What our customers say" heading). If they did not say, ask. Keep the page's existing layout and styles. Do not wrap the widget in fake review cards or star icons.

## 5. Check it

- Run the project's build or type check and fix anything you broke.
- Check the page has the widget's div once and the loader script once.
- The reviews appear when the page is opened in a browser. After the site is deployed and the page has been viewed, `get_widget_status` shows the website the widget was seen on.

Tell the user where you put the widget and which files you changed.
