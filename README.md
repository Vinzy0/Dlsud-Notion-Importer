# UDScraper

<img src="docs/banner.svg" width="100%" alt="UDScraper is a Chrome extension that reads DLSU-D LMS tasks and syncs them to a Notion database, skipping duplicates.">

UDScraper is a Chrome extension that reads assignments from the DLSU-D learning management system (LMS) and syncs selected tasks to a Notion database.

I built UDScraper solo, including the LMS scraper, Chrome popup, Notion sync, Cloudflare Worker, OAuth flow, and duplicate detection.

**Stack** · Chrome Manifest V3, vanilla JavaScript, HTML/CSS, `chrome.storage.local`, Cloudflare Workers, and the Notion API.

[Install from the Chrome Web Store](https://chromewebstore.google.com/detail/udscraper/jamijcijblckaaafclglengealiomidl)

![UDScraper popup showing the empty Tasks tab and the Fetch Tasks button](docs/udscraper-popup.jpg)

## Run it

1. Install from the store, or clone this repo and load its root folder via **Developer mode** and **Load unpacked** at `chrome://extensions`.
2. Sign in to the DLSU-D LMS and click **Fetch Tasks** from the extension popup on the dashboard.
3. In **Settings**, choose **Connect with Notion** and share a page. Select tasks and click **Send to Notion**.

Use the store build to try Notion sync. An unpacked copy needs its Chrome redirect URL registered with the Notion integration.

## Key decisions

- **Background scanning.** A Chrome service worker fetches LMS pages and passes their HTML to an offscreen document for parsing.
- **OAuth exchange.** A Cloudflare Worker exchanges the authorization code with Notion. The extension stores the resulting access token locally and sends selected tasks directly to the Notion API.
- **Duplicate detection.** The extension remembers task IDs after successful Notion writes and skips those IDs on later sends.

[Privacy policy](privacy-policy.md)
