# Glopper library

The built-in extension library shown under **Settings > Library** in Glopper.

This repository only lists extensions; each extension's source code lives in its own repository.

## Add an extension

To be listed here, an extension needs a public GitHub repository with:

- an `extension.json` file at the repository root (see [Writing an extension](https://github.com/porrijjj/glopper/blob/main/docs/guides/extending.md))
- a version tag for each release, such as `v1.0.0`
- a license

Open an issue with an entry for `library.json`:

```json
{
  "id": "flags",
  "name": "Flags",
  "by": "Bakers",
  "about": "Make and review flags.",
  "repo": "https://github.com/bakers/flags"
}
```

| Field | What it says |
|---|---|
| `id` | Matches `id` in `extension.json`. Must be unique in the library. |
| `name` | Display name (up to 100 characters). |
| `by` | Publisher or creator name (up to 100 characters). |
| `about` | Short description (up to 1,000 characters). |
| `repo` | Public GitHub repository URL (`https://github.com/OWNER/NAME`, without `.git`). |

Versions are not listed here; Glopper always installs the latest version tag.

## Safety

Extensions run with the full permissions of the person who installs them. Review an extension's source code before submitting it here.
