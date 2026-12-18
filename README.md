# App policies

Privacy policies and account-deletion pages for the Budget Tracker, Data Tracker, A-List Tracker, Apogee and SpaceCuriosity Android apps. These are the pages linked from each app's Google Play listing.

**Live site:** https://apps.spacecuriosity.com

## Pages

| App | Privacy policy | Delete account / data |
| --- | --- | --- |
| Budget Tracker | [/budget-tracker/privacy/](https://apps.spacecuriosity.com/budget-tracker/privacy/) | [/budget-tracker/delete-account/](https://apps.spacecuriosity.com/budget-tracker/delete-account/) |
| Data Tracker | [/data-tracker/privacy/](https://apps.spacecuriosity.com/data-tracker/privacy/) | Not needed (no account, data stays on the phone) |
| A-List Tracker | [/a-list-tracker/privacy/](https://apps.spacecuriosity.com/a-list-tracker/privacy/) | [/a-list-tracker/delete-account/](https://apps.spacecuriosity.com/a-list-tracker/delete-account/) |
| Apogee | [/apogee/privacy/](https://apps.spacecuriosity.com/apogee/privacy/) | [/apogee/delete-account/](https://apps.spacecuriosity.com/apogee/delete-account/) |
| SpaceCuriosity | [spacecuriosity.com/privacy-policy/](https://www.spacecuriosity.com/privacy-policy/) (on the website) | [/space-curiosity/delete-data/](https://apps.spacecuriosity.com/space-curiosity/delete-data/) |

The home page ([/](https://apps.spacecuriosity.com)) lists every app with links to its pages.

## How it's built

Plain static HTML with one shared stylesheet, no build step and no JavaScript. It follows the reader's light or dark mode.

```
index.html                         list of apps
style.css                          shared styles
<app>/privacy/index.html           privacy policy
<app>/delete-account/index.html    how to delete an account and its data
<app>/delete-data/index.html       how to delete data for an app without accounts
CNAME                              custom domain for GitHub Pages
.nojekyll                          serve files as they are, without Jekyll
```

Each page lives in its own folder as `index.html`, so URLs end in a clean `/privacy/` or `/delete-account/`.

## Local preview

From the repository root, run `python -m http.server 8000 --bind 127.0.0.1`. Open [the local index](http://127.0.0.1:8000/) and follow each app link. Serving the repository root keeps the absolute stylesheet and directory paths working.

Before publishing, compare [index.html](index.html) with the table above. Check all four privacy pages and three deletion pages on a narrow screen.

## Hosting

Served by **GitHub Pages** from the `main` branch, on the custom domain in [`CNAME`](CNAME). Anything merged to `main` is live within a minute or two. Keep the folder paths as they are, because the Play listings link to them.

## Updating a policy

1. Edit the page's `index.html` and change its **Last updated** date.
2. If a new app needs pages, copy an existing app's folder, update the text, and add a card for it in `index.html`.
3. Open a pull request and merge it to `main`.

To preview locally, run `python3 -m http.server` in this folder and open http://localhost:8000.

## Contact

Questions about these policies: contact@spacecuriosity.com
