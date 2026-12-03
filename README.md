# website

personal site, Quarto -> GitHub Pages. renders to docs/, Pages serves docs/.

status: active

- `quarto preview` to look at it (drafts hidden)
- `quarto preview --profile drafts` shows drafts, but writes them into docs/
- so ALWAYS run plain `quarto render` right before commit/push
- privacy.qmd is not in the navbar, it's the privacy link for the rclone Google app
- git history lives in ~/.repos/website (the .git here is just a pointer)
- lab notebook is _notes.md (notes.qmd is the field notes page)
