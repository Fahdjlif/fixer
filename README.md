# Fixer: Claude and ChatGPT in Adobe Lightroom Classic

Fixer is a Lightroom Classic plugin and a local **MCP server** that lets **Claude**, **ChatGPT** or any MCP app work in your **Adobe Lightroom Classic** catalog. You ask in plain language; the AI culls, keywords, finds, edits and exports photos with Lightroom's own flags, ratings, keywords, collections and develop settings.

![Fixer: Claude and ChatGPT working in Adobe Lightroom Classic](https://www.lingway.io/images/products/hero-fixer.webp)

**[Product page and download](https://www.lingway.io/products/fixer?utm_source=github)** · [Claude in Lightroom Classic: setup guide](https://www.lingway.io/blog/use-claude-in-lightroom-classic?utm_source=github) · [5-minute video](https://www.youtube.com/watch?v=4AhS73Es5lA)

This repository holds the documentation, example requests and the issue tracker. Fixer itself is a commercial plugin by [Lingway](https://www.lingway.io/?utm_source=github).

## What it does

- **Cull a shoot**: Fixer groups bursts into moments and measures sharpness and exposure on your computer. The AI looks at the best frames of each moment, picks one and rejects the rest. Nothing is deleted.
- **Titles, captions and keywords**: written into Lightroom's own fields, for your archive or for Adobe Stock and Shutterstock within each agency's limits.
- **Find photos by describing them**: the AI describes each photo once. Later, ask for "the drone shot of the river" and Fixer selects it in Lightroom.
- **Fix difficult RAW files**: describe what's wrong; the AI uses Lightroom's real tools (AI masks, exposure, color), with a snapshot saved first.
- **Check the catalog**: duplicates, photos without keywords or ratings, unused keywords and empty folders.
- **Export for every destination**: Instagram, client proofs with a watermark, full size for print.

## Safety

- Culls, copied looks, resets and changes to many photos ask you first in Lightroom, or every change if you prefer.
- Every change is one step in **Edit > Undo**, and the Fixer window lists everything the AI did. **Pause** Fixer at any time.
- Fixer never deletes photos: culling sets Lightroom's pick and reject flags.
- Runs on your computer. There is no Fixer server: the connector only talks to the Fixer plugin in Lightroom on the same computer, and the plugin's only internet request is a weekly licence check with Gumroad. What the AI looks at goes to your AI provider as part of your conversation. Previews of collections you mark as private never leave your computer.

## Requirements

- **Adobe Lightroom Classic 13 or later**, on macOS or Windows. It doesn't work in the cloud-based Lightroom app.
- **Claude Desktop** (one click), the **ChatGPT desktop app** or any other app that can run a local MCP server. Apps other than Claude Desktop need [Node.js](https://nodejs.org). Web versions of AI apps can't connect, because Fixer runs on your computer.
- No API key: Fixer uses the AI plan you already have. A paid plan is recommended, because one task uses many steps.

## Setup

1. **Add the plugin**: unzip the download, move the `Fixer.lrplugin` folder somewhere it can stay, then add it in Lightroom Classic with **File > Plug-in Manager**.
2. **Activate and connect**: paste the licence key from your receipt, click **Activate**, then click **Install in Claude Desktop…** or **Set up ChatGPT or another app…**
3. **Ask in plain language.**

Step-by-step guide with screenshots: [Claude in Lightroom Classic](https://www.lingway.io/blog/use-claude-in-lightroom-classic?utm_source=github)

## Example requests

- *"What's in my Lightroom catalog?"*
- *"Cull this shoot: one pick per moment, reject the rest."*
- *"Keyword these photos for Adobe Stock."*
- *"Find the drone shot of the river."*
- *"Export the picks for Instagram and as client proofs with a watermark."*

## Price

$20 a year on Gumroad, with every update while your membership runs. One membership works on 2 computers. [Get Fixer](https://www.lingway.io/products/fixer?utm_source=github).

## Support

Open an [issue](../../issues) for bugs and feature requests, or write to contact@lingway.io.

Adobe and Lightroom are trademarks of Adobe. Fixer is an independent plugin by Lingway.
