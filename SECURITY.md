# Security policy

## Reporting a vulnerability

Please report security problems privately by email to **support@get-rivet.com**, not in a public issue.

Include:

- the RIVET version (Settings shows it) and your Windows version and build
- what you found and why it is a security problem
- steps to reproduce it, if you have them

Reports are read by RIVET's developer. Please give a reasonable time for a fix to reach the Microsoft Store before you publish details.

## Supported versions

Only the current version on the Microsoft Store receives fixes. The Store updates RIVET automatically unless updates are turned off.

| Version | Supported |
| --- | --- |
| 3.7.x (current Store version) | Yes |
| Older 3.x | No, please update from the Store |
| RIVET 2.1 and earlier | No |

## Useful context

- RIVET always runs as a standard user. It never elevates itself. Machine-wide changes only run if you turn on Admin mode, and then Windows shows its own permission prompt for each one.
- The only internet connection RIVET's own code makes is the optional AI model download, and the downloaded file is checked against a known SHA-256 hash. See [PRIVACY.md](PRIVACY.md) for every network path.
- Local AI backends (Ollama, Foundry Local) are reached on 127.0.0.1 only.

Things we especially want to hear about: any network traffic not described in PRIVACY.md, any way to make RIVET change something without a preview, and any way to make RIVET act with administrator rights without Windows' prompt.
