# Decision Desk

A local-first workplace decision log. Record the rationale behind a decision, assign an owner, and keep follow-up dates visible.

## Use it

Open the [live workspace](https://attacker2007.github.io/decision-desk/) or open `index.html` in a modern browser. No account, server, or build step is required.

- Log a decision with its context, owner, team, status, next action, and optional follow-up date.
- Select a record to edit, archive, or restore it.
- Search by title, owner, team, rationale, or next action and filter by status.
- Use Follow-ups to see dated records in chronological order.
- Open **Data & backup** to export JSON or Markdown, import a JSON backup, or remove the initial examples. Imported records merge by ID.

## Privacy

Records are stored in the current browser's local storage. They do not sync between devices or users. Clearing browser data can remove them. Export backups regularly and handle exports according to your organization's information policies. This is a personal workspace, not a shared team database.

## Development

The app uses plain HTML, CSS, SVG and JavaScript. To serve it locally from this folder:

```sh
python -m http.server 8000
```

Visit `http://localhost:8000`. Run `node --check app.js` to check JavaScript syntax.

## Deploy

In GitHub repository settings, under **Pages**, select **Deploy from a branch**, then choose `main` and `/(root)`. The static site works under a repository subpath.
