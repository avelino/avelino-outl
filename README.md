# avelino-outl

This is my [outl](https://outl.app) workspace as a template. It has the structure and the templates I actually use, and no example content. The pages are the namespace indexes, the `Tasks` page and two templates.

The idea of publishing a personal workspace as a template comes from [kepano/kepano-obsidian](https://github.com/kepano/kepano-obsidian). The names and the structure here are from outl.

outl is a local-first outliner. Site: https://outl.app. Source: https://github.com/outlmd/outl.

## Use it

```bash
git clone https://github.com/avelino/avelino-outl
outl init ~/notes
cp -r avelino-outl/pages/. ~/notes/pages/
outl serve --once -w ~/notes
outl -w ~/notes doctor
```

`outl serve --once` reads the copied `.md` files into the workspace. Copying the files alone is not enough. `outl doctor` should end with `integrity OK`.

Then open `~/notes` in the desktop app, in the TUI (`outl -w ~/notes`) or on the phone.

If `~/notes` already has notes, copy into a new folder instead. These files are meant for a fresh workspace.

## How it is laid out

outl keeps pages as flat files in `pages/`. A namespace lives in the page title, so `templates/1on1` is the file `pages/templates-1on1.md`. A template is any page with a `template::` property. You apply one with `/template <name>` in the app, or with `outl template apply <name> --page <slug>`.

## Templates

**`templates/1on1`** is for a 1:1. It stamps `#1on1 | HH:MM` with four parts: what was left from the last 1:1, the suggested agenda, a `---` divider, and the notes of the conversation. I use it before each 1:1.

**`templates/interview`** is for an interview with a candidate. It stamps the question script, with context at the top and the contact at the end. Most questions are `TODO` items, so I can tick them off during the interview.

One thing to know: `templates/interview` has a `template::` property, so outl leaves its `TODO` questions out of queries, including the Open list on `Tasks`. Add `templates: include` to a query fence to bring template pages back. Builds from before outlmd/outl#721 still list those placeholders.

## Pages

**`Tasks`** is pinned to the sidebar. It has three live queries: open tasks, follow-ups tagged `#fup`, and tasks in progress.

**Namespace indexes.** `book`, `training`, `highlights`, `talk`, `wine` and `avelino.run` are the entry pages of their namespaces. A page titled `book/...` shows up under Nested pages of `book`, with no link to write by hand. The index pages start empty on purpose.

## Conventions I follow

- The daily journal is where things start. Meetings, tasks and reading notes begin as blocks of the day, tagged by kind (`#1on1`, `#meet`, `#read`).
- A person has a page with `type:: person` and is mentioned as `[[@Name]]`.
- A task is a block starting with `TODO`, and it becomes `DONE` when finished.
- Dates are ISO links, like `[[2026-01-05]]`.

## License

MIT
