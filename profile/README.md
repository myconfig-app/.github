# MyConfig

Still keeping passwords in a text file? MyConfig encrypts just the passwords and API keys inside your config files and notes, right where they are. The rest of the file stays readable, and git diffs show only what changed.

<img alt="MyConfig: a DB_PASSWORD line whose value is an encrypted mycfg token, with AES-256-GCM, Argon2id, 30 file formats and nothing sent to any server" src="https://raw.githubusercontent.com/myconfig-app/.github/main/profile/myconfig.png">

```bash
brew tap myconfig-app/myconfig
brew trust --tap myconfig-app/myconfig
brew install --cask myconfig
```

Free. macOS 13.5 or later, Apple silicon. No account, and nothing is sent to any server. [Website](https://myconfig.app)

| Repository | What it's for |
|---|---|
| [myconfig](https://github.com/myconfig-app/myconfig) | Bugs, ideas and security reports, in English or 한국어 |
| [homebrew-myconfig](https://github.com/myconfig-app/homebrew-myconfig) | Install and releases |
| [myconfig-plugin](https://github.com/myconfig-app/myconfig-plugin) | Plugin for AI coding agents |

The app's source code is not public.
