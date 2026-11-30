# UDScraper study notes

UDScraper turns assignments visible in a signed-in DLSU-D LMS session into task pages in Notion. The Chrome popup is the control panel. A Chrome service worker runs the scan and handles the Notion sign-in flow. A separate Cloudflare Worker exchanges the Notion authorization code.

## Main data flow

1. **Find assignments.** When you click **Fetch Tasks**, [actions.js](../actions.js) runs a small script from [scraper.js](../scraper.js) on the active LMS dashboard. It collects subject links from the To-Do widget.
2. **Fetch and parse pages.** [background.js](../background.js) fetches the subject pages and passes their HTML to [offscreen.js](../offscreen.js). That hidden Chrome document uses `DOMParser` to turn the HTML into a page structure. The scraper extracts each task's name, subject, due date, and LMS link, and generates an ID.
3. **Show tasks.** The background worker removes repeated IDs in the scan and saves the results to `chrome.storage.local`. The popup reads the cache, and [ui.js](../ui.js) renders the Tasks view.
4. **Connect Notion.** Chrome opens Notion's consent screen. After Notion sends back a short-lived authorization code, [worker.js](../worker.js) exchanges it with Notion. The Chrome service worker creates a **DLSUD Tasks** database under a page the integration can access, then saves the access token and database ID in local extension storage.
5. **Send tasks.** The popup passes the selected tasks, or all active tasks when you click **Sync All**, to [notion.js](../notion.js). It posts task properties to the Notion API. Each successful response adds the task ID to a set that the popup saves locally.

## The three hardest parts

1. **Reading LMS pages that look different.** A subject can show an assignment table or lead straight to one assignment. The parser handles both. In a table it looks for the **Due** column by its header, and it can fall back to a date-like value in another cell. A change to LMS markup can break those assumptions.
2. **Connecting Notion when the popup closes.** The Chrome service worker runs sign-in because the popup can disappear when the authorization window opens. The Cloudflare Worker uses the integration secret on the server to trade the code for an access token. Chrome generates the redirect URL from the extension ID, so the URL for an unpacked copy must be registered with the Notion integration. [Chrome Identity](https://developer.chrome.com/docs/extensions/reference/api/identity#method-getRedirectURL) · [Notion OAuth](https://developers.notion.com/guides/authorization/overview#oauth-integration-auth-flow-set-up)
3. **Knowing what a retry should skip.** Task IDs come from the subject, name, and LMS link. The sync code marks an ID only after Notion responds successfully, so a reported failure can be retried. Because the record is local, another browser profile or clearing extension storage can allow the same task to be created again.

## Interview questions and short answers

1. **What problem did you solve?** Students can move LMS assignments to Notion without copying each title, link, and due date by hand.
2. **What did you build yourself?** I built the scraper, popup, Notion sync, OAuth flow, Cloudflare Worker, and duplicate detection.
3. **How does the scraper find classes to scan?** It reads subject links from the To-Do widget on the LMS dashboard.
4. **Why use an offscreen document?** The service worker can fetch HTML, and the offscreen document provides `DOMParser` to read that HTML as a page.
5. **What happens when a task has no usable due date?** The extension can still send the task. The Notion request omits the due date field.
6. **How do the two workers differ?** Chrome's service worker runs extension tasks. The Cloudflare Worker exchanges the OAuth code with Notion using the server-side integration secret.
7. **Where does the extension keep the Notion connection?** It saves the access token and database ID in `chrome.storage.local` after database setup succeeds.
8. **What happens if one task fails during a sync?** The loop counts the failure and continues. The failed task ID stays eligible for a retry.
9. **Is duplicate detection shared across devices?** No. Each browser profile tracks successful sends in its own extension storage.
10. **What do the automated tests cover?** `node tests/unit.test.js` checks copies of the subject cleanup, date parsing, and urgency helpers. Live LMS scanning and Notion OAuth need a browser check.
