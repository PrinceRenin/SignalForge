# SignalForge

SignalForge turns the daily flow of news and market data into a library you can talk to.
It collects articles from news sites and feeds and prices from market APIs, enriches every
article with AI (classification, extraction and intelligence), and lets you explore the
result through chat, with market prices and watchlists alongside.

This repository is the public home for SignalForge **releases, installers, documentation
and project updates**.

## Download

**[⬇ SignalForge Discover for Windows (latest release)](https://github.com/PrinceRenin/SignalForge/releases/latest)**

On the release page, download `SignalForgeDiscover-Setup-<version>.exe` under **Assets**.

| | |
| --- | --- |
| System | Windows 10 or 11, 64-bit |
| Disk space | About 300 MB |
| Admin rights | Not needed (installs for your user only) |
| Internet | Needed: articles are searched online, and the app calls the AI services you set up |

## What is SignalForge Discover?

Discover is the desktop app for exploring the SignalForge article library:

* **Chat** with the library: ask questions and get answers built from the articles, with
  the sources shown.
* **Deep dive**: turn it on in chat for a fuller answer that also searches the web.
* **Connected stories**: see what led to a story, which other news belongs to it, and the
  news behind unusual gold and crypto days.
* **News map**: see where the news happens, coloured by category, and open the articles for
  any place.
* **Find hidden patterns**: related stories, entities and themes across thousands of
  articles.
* **Market prices**: gold and crypto price history next to the news.
* **Watchlists** for the topics you follow.

Chats, settings and keys are stored on your computer, and the keys are encrypted with
Windows' own protection (DPAPI). The app does use online services: your questions go to the
AI service you set up, a Deep dive also sends search terms to Exa or Tavily, and the map is
loaded from [OpenFreeMap](https://openfreemap.org/), which sees your internet address and the
areas you view.

## Before you install: what you need

At first start, the app asks for two API keys from [aicredits.in](https://aicredits.in):

1. **A chat API key**, for answering your questions.
2. **An embedding API key**, for searching the articles. It can be the same key.

The service address and the models are already set up. To use another OpenAI-compatible
service instead, click **Use a different service** on the setup screen and enter its
address; it must offer the app's chat models (names such as `openai/…` or `google/…`)
and `text-embedding-3-small`.

## Install

1. Download the installer from the [latest release](https://github.com/PrinceRenin/SignalForge/releases/latest).
2. Run it. Because the installer is not code-signed yet, Windows may show
   **"Windows protected your PC"**. Choose **More info → Run anyway**.
3. Finish the installer and start **SignalForge Discover** from the Start menu.

## First start

1. The setup screen opens. The data folder is already filled in; change it if you like.
2. Enter your **chat API key** and **embedding API key**.
3. Click **Save and start**.

You can now ask questions about the news. New articles are added every day, and the
gold and crypto price charts update automatically.

You can change any of these settings later on the **Settings** page.

## Updating

Download the newer installer and run it. It upgrades the app in place; your chats and
settings are kept. Close the app first (the installer will ask).

## Where your data is

| What | Where |
| --- | --- |
| Chats and settings (keys encrypted) | `%LOCALAPPDATA%\SignalForgeDiscover\Data`, or the folder you chose at setup |
| Logs | `%LOCALAPPDATA%\SignalForgeDiscover\logs\desktop.log` |

Uninstalling (Windows **Settings → Apps → SignalForge Discover → Uninstall**) removes
the app but keeps these folders, so a reinstall picks up where you left off. Delete them
by hand to remove everything.

## Troubleshooting

| Problem | What to do |
| --- | --- |
| "Windows protected your PC" | The installer is not code-signed yet. Choose **More info → Run anyway**. |
| "The article library cannot be reached" | Check your internet connection. If it works and the message stays, update to the latest version or tell the project owner. |
| Chat answers fail | Check the chat API URL, key and that the service offers the model shown in the chat. |
| "SignalForge Discover is already running" | It is open already; look in the taskbar. |
| The app opens in a web browser instead of its own window | Microsoft Edge WebView2 is missing. Install the [WebView2 Runtime](https://developer.microsoft.com/microsoft-edge/webview2/) and restart the app. |
| Anything else | Send the project owner the file `%LOCALAPPDATA%\SignalForgeDiscover\logs\desktop.log`. It contains no keys. |

## How SignalForge works

SignalForge is a set of components that each own one step of a data lakehouse:

```text
 News sites, feeds, price APIs
        │  collect                        Raw
        ▼
 Raw tables          one set per source
        │  unify and de-duplicate         Core
        ▼
 Silver tables       one row per article
        │  AI enrichment and embedding    Insight
        ▼
 Gold tables and article vectors
        │  read                           Discover (this app)
        ▼
 Chat, patterns, prices, watchlists
```

| Component | What it does |
| --- | --- |
| **Raw** | Crawls news providers and fetches market prices into raw Delta Lake tables |
| **Core** | Unifies the raw tables into one de-duplicated table per entity (the silver layer) |
| **Insight** | Enriches articles with AI (classification, extraction, intelligence), aggregates prices and publishes article vectors (the gold layer) |
| **Discover** | The app for chatting with and exploring the library; available here as a Windows installer |
| **Sentinel** | Watches data quality across the raw, silver and gold layers |

Discover only **reads** the library; it never changes it.

## Releases and updates

See [Releases](https://github.com/PrinceRenin/SignalForge/releases) for downloads and
[CHANGELOG.md](CHANGELOG.md) for what changed in each version.

## Licence

See [LICENSE](LICENSE).
