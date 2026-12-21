# PP — Git Field Editor

`index.html` is a single-page editor for the fields stored in `data/content.json`. It reads and writes that file through the GitHub API, so the repository itself is the database. Every save becomes a commit.

## Use it

1. Open `index.html`. You can open it locally, or enable **Settings → Pages → Deploy from branch → main / (root)** and visit `https://robinsolanki7001.github.io/PP/`.
2. The fields load on their own, because reading a public repo needs no token.
3. To save, paste a [fine-grained token](https://github.com/settings/personal-access-tokens/new) that has **Contents: Read and write** on this repo only. Then edit the fields and click **Commit changes**.

The token stays in the page's memory. If you tick "Remember", it goes into this tab's sessionStorage instead. It is never committed.

## Features

- Field types: text, textarea, number, email, url, date, color, boolean, select
- You can add, remove and reorder fields, and changed fields are highlighted
- You can set your own commit message for each save
- The history panel shows the file's commits, and you can load an older version and commit it to restore it
- The editor detects conflicts: if the file changed on GitHub after you loaded it, the save is refused
- The owner, repo, branch and file path can all be changed, so the editor works with any repo

## Data format

```json
{
  "fields": [
    { "key": "siteName", "label": "Site name", "type": "text", "value": "My Site" },
    { "key": "theme", "label": "Theme", "type": "select", "options": ["light", "dark"], "value": "light" }
  ]
}
```

The editor also accepts a plain flat object such as `{ "siteName": "My Site" }`. It works out each field's type from its value.
