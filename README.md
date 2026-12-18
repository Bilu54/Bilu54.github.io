# bilu54.github.io

My portfolio. Live at https://bilu54.github.io

## Editing the site

All the words on the homepage live in three plain-text files in the `_data` folder:

| File | What it holds |
|---|---|
| `_data/profile.yml` | Top of the page, intro, stats, story, contact links, resume |
| `_data/projects.yml` | The project cards under "Selected work" |
| `_data/experience.yml` | OPEX and Davlyn roles, leadership and community cards |

To change something:

1. Open the file on github.com and click the pencil icon.
2. Edit the text. Keep the indentation and the `- ` at the start of list items exactly as they are.
3. Click **Commit changes**. The site updates in about a minute.

If a line contains a colon (`:`), wrap the whole text in quotes, like `- 'Wrote this: a note'`.

### Common jobs

- **Reorder projects:** move a whole project block (from its `- title:` line to the next one). The EE-01, EE-02 numbers update by themselves.
- **New photo:** upload it into `img/`, then put its file name in `photo:`.
- **Add the resume:** upload the PDF into `assets/`, then write its name after `resume:` in `profile.yml`.
- **Undo a mistake:** every change is saved in the commit history, so any earlier version can be restored.

The project detail pages are in `projects/` and are plain HTML.
