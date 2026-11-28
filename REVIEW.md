# Review guide

## .jumi.yml

- Removing or misspelling a login in `trusted_senders` looks harmless
  and silently stops that bot from steering Jumi in every repository.
  A GitHub App login always ends in `[bot]`.
- Adding a login to `trusted_senders` grants it the ability to start
  paid work in every repository that inherits the list, so the pull
  request must say why.
- Any of `setup`, `verify`, `conflict_regenerate`, `review_exclude`,
  or `automerge` in this file is wrong.
- `trusted_senders: []` is invalid. Removing the key instead falls back
  to write access in repositories without their own list.
