# Privacy Policy — Data Scraper

**Effective: May 10, 2026**

Data Scraper is a Safari Web Extension that extracts tabular data from the
webpage you are actively viewing. Everything it does runs locally on your
Mac. The author and the app collect no data of any kind.

## What we collect

**Nothing.** Data Scraper has no analytics, no error reporting service, no
remote logging, and no user accounts. It never reads from or writes to any
network endpoint. The extension does not contain a third-party SDK.

## What we access

While the popup is open and you have clicked the toolbar icon, the
extension reads the **DOM of the currently active tab** in order to find
and extract repeating data structures (tables, lists, card grids). It does
this only when you explicitly invoke it. It does not run in the background,
does not access tabs you did not click on, and does not access browsing
history, bookmarks, or any other Safari data.

When you click **Download CSV** or **Copy table**, the extracted data is
written to a CSV file on your Mac or to your local clipboard. That data
never leaves your machine.

## What we share

**Nothing.** No data is transmitted to the author, to Apple, to any
analytics provider, or to anyone else. There is no server side to this
software.

## Permissions explained

The extension requests three Safari permissions:

- **`activeTab`** — read the page you are currently viewing, only after you
  click the toolbar icon.
- **`scripting`** — inject the detection code into the active tab.
- **`clipboardWrite`** — write the extracted table to your clipboard when
  you click "Copy table."

These are the minimum permissions required to do the one job the extension
does.

## Changes to this policy

If material changes to data handling are introduced in a future version of
Data Scraper, this page will be updated and the change will be summarized
in the release notes. Because the current version handles no data, any
such change would require a deliberate code change and would be visible
in the app's permissions list.

## Contact

Questions about this policy can be sent to **ppatel@fdd.org**.
