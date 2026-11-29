**English** | [Deutsch](docs/README.de.md)

<div align="center">

# 📡 codeatorium-status

**One small public file that tells my apps which versions of the shared packages are current.**

![Status](https://img.shields.io/badge/Status-active-A3E635)
![Plan](https://img.shields.io/badge/Plan-free-2563eb)
![Runtime](https://img.shields.io/badge/GitHub-Pages-6B7280)

</div>

---

> This project is purely private and mainly made for myself. I'm happy to share it and welcome your feedback. It is a hobby without active app maintenance, so please be patient with issues and requests.

## What it is

The file [`public/status.json`](public/status.json) is published at:

```
https://gerrys-codeatorium.github.io/codeatorium-status/status.json
```

Apps built with my design template read it when the developer info opens and show next to each version whether it is current, whether an update is available or whether a newer version is in test.
It contains no app names and no personal data.

## Format

| Key | Meaning |
|---|---|
| `schema` | kind of file, always `codeatorium-status` |
| `schemaVersion` | layout of the file, currently `1` |
| `packages.<name>.latest` | newest released version |
| `packages.<name>.testing` | version in test (pre-release) or `null` |

## Updating

After a release of a package, change its entry in `public/status.json` and push.
The workflow publishes the file; changes to `*.md` and `docs/` do not trigger it.

## Privacy

When an app reads the file, GitHub receives the user's IP address, as with any web request.
Public apps mention this in their privacy notice.
