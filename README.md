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
| Disk space | About 300 MB for the app, plus room for the article library (a few hundred MB, growing over time) |
| Admin rights | Not needed (installs for your user only) |
| Internet | Needed: the app downloads the article library and calls the AI services you set up |

## What is SignalForge Discover?

Discover is the desktop app for exploring the SignalForge article library:

* **Chat** with the library: ask questions and get answers built from the articles, with
  the sources shown.
* **Find hidden patterns**: related stories, entities and themes across thousands of
  articles.
* **Market prices**: gold and crypto price history next to the news.
* **Watchlists** for the topics you follow.

Everything you do stays on your computer: chats, settings and keys are stored locally,
and the keys are encrypted with Windows' own protection (DPAPI).

## Before you install: what you need

At first start, the app asks for three things:

1. **An S3 access key and secret key.** They give the app read access to the SignalForge
   article library. The installer contains no keys: **ask the project owner for yours**.
   Keep it to yourself; it is tied to you.
2. **A chat API**: the address (URL) and API key of an OpenAI-compatible service. The
   chat models in the app use names such as `openai/…` or `google/…`, so the service
   must offer models under those names (an AI gateway, for example).
3. **An embedding API**: the URL and API key of an OpenAI-compatible service that offers
   the `text-embedding-3-small` model. This is often the same service as the chat API.

## Install

1. Download the installer from the [latest release](https://github.com/PrinceRenin/SignalForge/releases/latest).
2. Run it. Because the installer is not code-signed yet, Windows may show
   **"Windows protected your PC"**. Choose **More info → Run anyway**.
3. Keep **Local Qdrant vector server** ticked (recommended). It makes searching much
   faster. Without it, the app keeps the library in a plain folder instead.
4. Finish the installer and start **SignalForge Discover** from the Start menu.

## First start

1. The setup screen opens. The data folder is already filled in; change it if you like.
2. Enter your **S3 access key and secret key** and click **Test access**. It should say
   the keys can read the article library.
3. Enter your **chat API** and **embedding API** URLs and keys.
4. Click **Save and start**.

The first start then downloads the article library (about 200 MB). **This can take 5 to
20 minutes.** Leave the app open; the article count stays at 0 until the first part has
arrived, then it fills in. After that the app only downloads what is new, once a day or
when you click **Refresh now**.

You can change any of these settings later on the **Settings** page.

## Updating

Download the newer installer and run it. It upgrades the app in place; your chats,
settings and article library are kept. Close the app first (the installer will ask).

**Upgrading from 1.0.x:** those versions had an S3 key built in, and 1.1.0 does not. After
upgrading, open **Settings**, enter the S3 key you were given, and save.

## Where your data is

| What | Where |
| --- | --- |
| Chats and settings (keys encrypted) | `%LOCALAPPDATA%\SignalForgeDiscover\Data`, or the folder you chose at setup |
| Article library | `%LOCALAPPDATA%\SignalForgeDiscover\qdrant` |
| Logs | `%LOCALAPPDATA%\SignalForgeDiscover\logs\desktop.log` |

Uninstalling (Windows **Settings → Apps → SignalForge Discover → Uninstall**) removes
the app but keeps these folders, so a reinstall picks up where you left off. Delete them
by hand to remove everything.

## Troubleshooting

| Problem | What to do |
| --- | --- |
| "Windows protected your PC" | The installer is not code-signed yet. Choose **More info → Run anyway**. |
| The article count stays at 0 | The first download takes 5 to 20 minutes. Keep the app open. If it is still 0 after 30 minutes, check **Settings → Test access** and your internet connection. |
| **Test access** fails | Check that you copied both keys completely, with no spaces. If they still fail, ask the project owner; the key may have been replaced. |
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
| **Control** | Runs and monitors the pipelines |
| **Sentinel** | Watches data quality across the raw, silver and gold layers |

Discover only **reads** the library; it never changes it.

## Releases and updates

See [Releases](https://github.com/PrinceRenin/SignalForge/releases) for downloads and
[CHANGELOG.md](CHANGELOG.md) for what changed in each version.

## Licence

See [LICENSE](LICENSE). The Windows installer includes
[Qdrant](https://github.com/qdrant/qdrant), licensed under the Apache License 2.0.
