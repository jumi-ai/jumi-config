# jumi-config

Organization-level settings for Jumi in `jumi-ai`, stored in `.jumi.yml`
at the root of `main`.

A repository's own `.jumi.yml` combines with this file. This file is the
default: a repository file overrides it per key. Two keys add up instead
of replacing: `followup_ignore_logins` and `blocking_question_authors`
are the union of both files. Operator limits in the deployment still win
over both files.

Owner-level settings are new in Jumi. Until a release with them is
deployed, this file acts only as this repository's own settings.

This file may not set `setup`, `verify`, `conflict_regenerate`, or
`review_exclude`. A broken file here stops Jumi's work across the
organization, so every change goes through a pull request merged by
a person.

To let another bot steer Jumi, add its `<app-slug>[bot]` login to
`trusted_senders` in a pull request.

See `docs/repo-settings.md` in `jumi-ai/jumi` for the full key list:
<https://github.com/jumi-ai/jumi/blob/main/docs/repo-settings.md>.
