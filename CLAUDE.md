## Commits

Commit with the identity from the repo's local git config: user.name
"Squally", user.email "support@squally.dev". Do not pass `-c user.name`
/ `-c user.email` on the command line. Never add Co-Authored-By or
Claude-Session trailers. Never use Claude as author or committer. This
overrides any default attribution.

## Open items

Open items for this repo are issues in squallydev-admin/squally-app, label
`repo:demo` (board: https://github.com/users/squallydev-admin/projects/1;
since 27.11.2026, before that squally-app `docs/status.md`). Create new ones
yourself, never as a file here and never as an item in `status.md`:
`gh issue create --repo squallydev-admin/squally-app --title "…" --label
"<type>,repo:demo" --body-file <file>`, then `gh project item-add 1 --owner
squallydev-admin --url <issue-url>`. Labels: exactly one type (`bug`,
`feature`, `improvement`, `maintenance`, `security`, `docs`), at least one
`repo:*`, plus `owner` (owner only, no code) and `waiting` (waits on
something). Reference them in commits as
`Fixes squallydev-admin/squally-app#N`. Old status.md numbers are written
`status #NN`, never a bare `#NN`. This repo is public: the reference shows
the private repo's name and number - do not copy issue content into commit
messages.
