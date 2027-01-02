# Polka AI · Save a link, find it by what you remember

[Русский](README.md) · **English**

Polka AI is a personal library for videos, links, screenshots and notes. Save something from your phone or browser, then ask for it in your own words.

<p align="center">
  <a href="https://polkashelf.ru/en/#demo">
    <picture>
      <source media="(max-width: 580px)" srcset="images/en/cover-mobile.jpg">
      <img src="images/en/cover.jpg" width="100%" alt="Polka AI on desktop and mobile, with the same breakfast spot open on both devices">
    </picture>
  </a>
</p>

> “Where was that croissant with lavender honey?”

Polka finds the video, brings up the restaurant card and tells you whether you can still get breakfast at two. [Try the demo without signing in](https://polkashelf.ru/en/#demo). It has 21 sample cards and prepared answers.

<p align="center">
  <a href="https://github.com/finesk0/polka-ai/releases/latest/download/Polka-Windows-x64.msi"><img src="images/en/get-windows.png" width="270" alt="Download Polka for Windows 10 and 11, x64 MSI"></a>
  <a href="https://github.com/finesk0/polka-ai/releases/download/extension-v1.0.1/Polka-Extension-1.0.1.zip"><img src="images/en/get-extension.png" width="270" alt="Download the Chrome and Yandex Browser extension, ZIP"></a>
</p>

**[Open in Telegram](https://t.me/PolkaShelfAi?startapp)** · [Use the web app](https://app.polkashelf.ru/?lang=en) · [Read the English guide](https://polkashelf.ru/en/guide) · [Compare plans](#plans)

**Already using the bot?** Choose **Sign in with Telegram** on each device to open the same library. If Telegram is on your phone, scan the QR code. Check the device and both words before confirming.

**Prefer to start without Telegram?** [Create a separate web library](https://polkashelf.ru/en/guide/web) with a passkey. Keep your recovery code in a safe place. This library stays separate from your Telegram account.

To switch the bot to English, send `/language en` to [@PolkaShelfAi](https://t.me/PolkaShelfAi). Use `/language ru` for Russian.

[Browser extension](#save-from-your-browser) · [AI chat](#ask-polka) · [Folder tree](#explore-your-library-on-desktop) · [MCP widget](#connect-your-ai-assistant-with-mcp) · [Installation](#install-on-your-devices)

## A restaurant video or a shot list?

You see a coffee cup fill the frame. The camera pulls back to reveal the skyline. Save the video on its own and Polka files the restaurant under **Where to eat**. Add “Open my video with the same cup transition” and Polka saves the idea under **Video ideas** with a summary about the shot.

<p align="center"><a href="https://polkashelf.ru/en/#demo"><img src="images/en/choice.jpg" width="600" alt="The same reel saved as White Rabbit restaurant and as a camera transition idea"></a></p>

On Instagram, tap the paper plane, choose **Share → Telegram → Polka AI** and add a note if you like. You can also paste a link into the bot. To get a reminder, add “Remind me on Thursday morning.” Check your time zone in Polka before scheduling.

## Save from your browser

Click the Polka icon to save the current page. Start typing to pause the countdown. You can add a reason, set a reminder or cancel. Right-click a link, picture or selection to save just that part.

<p align="center">
  <img src="images/en/extension-start.png" width="30%" alt="Browser popup for a rosemary focaccia recipe">
  <img src="images/en/extension-reminder.png" width="30%" alt="A note and a reminder to bake for Saturday lunch">
  <img src="images/en/extension-saved.png" width="30%" alt="Confirmation with an Open card button">
</p>

1. [Download the extension ZIP](https://github.com/finesk0/polka-ai/releases/download/extension-v1.0.1/Polka-Extension-1.0.1.zip) and unpack it to a folder you can keep.
2. Open `chrome://extensions` in desktop Chrome or `browser://extensions` in Yandex Browser. Turn on **Developer mode**, click **Load unpacked** and select the folder containing `manifest.json`.
3. Sign in to the [web app](https://app.polkashelf.ru/?lang=en) in that browser profile, pin the extension and try it on a recipe.

The extension uses your browser’s interface language. To update an unpacked copy, replace the files in the same folder and click **Reload** on the extensions page.

## Ask Polka

[Open the AI chat](https://app.polkashelf.ru/?ask&lang=en) even if your library is empty. Upload a screenshot with **+**, ask for a filming plan or get help with an error. Ask a follow-up like “What if I only have a cup?” to adapt the plan.

<p align="center"><img src="images/en/conversation.jpg" width="600" alt="A follow-up about filming a café ad and a search for a saved breakfast spot"></p>

Polka checks your library first. If your cards don’t cover the question, it can use outside information and search the web. Open the linked cards or sources to check the details.

You can also stay in the [Telegram chat](https://t.me/PolkaShelfAi). Ask “Show me my recipes,” tap a number to read the matching card and go back to the list. Ask for the saved places from your last trip, or ask Polka to move a reminder.

## Explore your library on desktop

[![Polka desktop in dark mode with recent saves and folders](images/en/desktop-night.png)](https://polkashelf.ru/en/#demo)

Open **Tree** to see how folders and cards fit together. Follow a branch or search for a word you remember. Open the original, copy a summary or ask for a deeper analysis.

[![The Where to eat folder expanded into a tree with four restaurant cards in Moscow](images/en/tree-branch.png)](https://polkashelf.ru/en/#demo)

- **Import** bookmarks from Instagram or TikTok exports and YouTube playlists from Google Takeout. Preview the archive on your device. Pro can hold up to 10,000 imported links. Select up to five at once for analysis. Only the items you turn into new cards count toward the card limit.
- **Share a card** with a friend on Polka. Preview the title, note and short summary before sending. Your detailed analysis stays private.
- **Cook from a saved recipe.** Open its shopping list, check off ingredients you have and copy just the missing items. Reminders are optional.

<p align="center"><img src="images/en/plans.jpg" width="580" alt="A shopping list for syrniki and reminders for a recipe and a museum visit"></p>

## Connect your AI assistant with MCP

Use your library in Codex, Claude, ChatGPT, Cursor or Antigravity through the Model Context Protocol. Compatible clients with MCP Apps can display an interactive Polka widget. Other MCP clients can return text results.

<p align="center">
  <img src="images/en/mcp.png" width="48%" alt="Search and browse your saved cards in the Polka MCP widget">
  <img src="images/en/mcp-card.png" width="48%" alt="An open card showing its source, your note and a breakfast tip">
</p>

1. In [Polka](https://app.polkashelf.ru/?lang=en), open **Account** and find the **MCP** section. Generate a personal link.
2. Add the URL as a remote MCP server in your client’s private settings. Choose **Streamable HTTP** if prompted.
3. Start a new chat and ask “Show my latest Polka saves” or “Which tools did I save for editing interviews?”

**Keep the link private.** It grants read and save access. Use a separate link for each client and revoke access in Account when you stop using it. The external service receives the cards it requests. [Connection guide](https://polkashelf.ru/en/#mcp)

## Install on your devices

- **Windows 10 and 11, x64** · [Download the MSI](https://github.com/finesk0/polka-ai/releases/latest/download/Polka-Windows-x64.msi). Open Polka, confirm sign-in in Telegram and press **F10** for settings and updates. Versions 1.1.0 and up verify signed updates and install them on exit when enabled. If you have 1.0.0, run the current installer once. The MSI has no publisher certificate. If Windows blocks it, keep protection enabled and use the web app.
- **Mac and Linux** · [Open Polka in your browser](https://app.polkashelf.ru/?lang=en). You can use the extension without installing a desktop app.
- **iPhone and Android** · Open the [Telegram Mini App](https://t.me/PolkaShelfAi?startapp) or add the web app to your home screen.

## Plans

| Per 30 days | Free | Pro |
| --- | ---: | ---: |
| Price | 0 | 149 Telegram Stars |
| New cards | 15 | 150 |
| Detailed analyses | 2 | 15 |
| Questions | 10 | 100 |
| Automatic sorting actions | 40 | 400 |

Both plans include reading existing cards, writing notes, reminders, export, MCP and the widget. New links saved through MCP use the same allowance. External AI services may require their own subscription. Failed saves don’t use up a card.

[See current terms](https://polkashelf.ru/en/#plans). Manage renewal with `/plan` in Telegram. For payment issues, use `/paysupport`. For anything else, [contact support](https://app.polkashelf.ru/?support&lang=en).

---

Polka AI (Полка) is built by [Valerii Finesko](https://finesko.polkashelf.ru/work/polka/en.html) ([@finesk0](https://github.com/finesk0)). This repository hosts product guides, screenshots and [public downloads](https://github.com/finesk0/polka-ai/releases). The application source code is private.
