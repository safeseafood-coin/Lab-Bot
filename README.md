![Lab-Bot](assets/safe-seafood-coin-wallet-desktop-app-banner.png)

# Lab-Bot

Node.js Discord bot repository in the Safe SeaFood Coin account. The downloads below are the companion Safe SeaFood Coin desktop app.

<p align="center"><a href="https://github.com/safeseafood-coin/Lab-Bot/blob/HEAD/LICENSE"><img src="assets/badge-license.svg" alt="License"></a> <a href="https://github.com/safeseafood-coin/safe-seafood-coin-wallet/releases/latest"><img src="assets/badge-release.svg" alt="Release"></a></p>

## Downloads - v1.1.0.8

<p align="center"><a href="https://github.com/safeseafood-coin/safe-seafood-coin-wallet/releases/latest/download/safe-seafood-wallet-v1.1.0.8-windows.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/safeseafood-coin/safe-seafood-coin-wallet/releases/latest/download/safe-seafood-wallet-v1.1.0.8-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/safeseafood-coin/safe-seafood-coin-wallet/releases/latest/download/safe-seafood-wallet-v1.1.0.8-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`safe-seafood-wallet-v1.1.0.8-windows.exe`](https://github.com/safeseafood-coin/safe-seafood-coin-wallet/releases/latest/download/safe-seafood-wallet-v1.1.0.8-windows.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`safe-seafood-wallet-v1.1.0.8-macos.dmg`](https://github.com/safeseafood-coin/safe-seafood-coin-wallet/releases/latest/download/safe-seafood-wallet-v1.1.0.8-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`safe-seafood-wallet-v1.1.0.8-linux.zip`](https://github.com/safeseafood-coin/safe-seafood-coin-wallet/releases/latest/download/safe-seafood-wallet-v1.1.0.8-linux.zip) |


## What this repository does

Lab-Bot is a Discord bot written in JavaScript for Node.js. The package manifest names it `tipbot` and describes it as a crypto coin tip bot for Discord. The bot connects to Discord with the discord.js library, reads commands from server messages and keeps its settings in the config directory.

The entry point is `bot/bot.js`. The bot uses a focused set of Node.js libraries for its work: `discord.js` for the Discord connection, `bitcoin` for address handling, `chrono-node` and `moment-timezone` for date and time parsing, `numeral` for number formatting, and `request` for HTTP calls. Babel compiles the source with the `babel-preset-node8` preset, so the code can use newer JavaScript syntax on the Node.js runtime.

The repository includes a PM2 process example in `ecosystem.config.js.example`, a Windows helper file named `windows-install.bat`, and a lock file that pins the dependency tree. The bot is a supporting project in the Safe SeaFood Coin account. It is not the wallet application, and it does not hold user keys.

## Who uses it

Lab-Bot is for account maintainers and community moderators who run a Discord server and want the bot online for the community. The bot runs as a long-lived process. A moderator starts it once on a Windows, Linux or macOS host, keeps it running with PM2 or a process manager, and restarts it after a configuration change.

Developers also use the repository to change bot behaviour. The source is split between the `bot` directory for runtime code and the `config` directory for settings, so a change starts there. The README in this repository lists the tools that the bot needs before the first start: Git, Node.js, npm, PM2 and Yarn.

If you are looking for the crypto wallet itself, use the [official Safe SeaFood Coin Wallet release](https://github.com/safeseafood-coin/safe-seafood-coin-wallet/releases/latest) or read the [wallet download guide](https://github.com/safeseafood-coin/ssf-wallet-guide/blob/HEAD/safe-seafood-coin-wallet-download.md). Lab-Bot does not replace the wallet.

## Setup

Follow the steps from the repository README. Install the tools first: Git, Node.js version 8 or later, npm, PM2 and Yarn. Confirm each tool from a terminal with `git --version`, `node -v`, `npm -v`, `pm2 -v` and `yarn --version`.

1. Get the repository files onto the machine that will run the bot.
2. Open a terminal in the bot root directory, the folder that holds `package.json`.
3. Run `npm install` to install the dependencies from the lock file.
4. Copy `ecosystem.config.js.example` to a PM2 configuration file and fill in the settings for your server.
5. Fill in the files in the `config` directory with the values the bot needs.
6. Start the bot with `yarn start` or `pm2 start ecosystem.config.js`.

On Windows, `windows-install.bat` is a helper file in the repository root. The manual steps work on Windows, Linux and macOS in the same way. If the start command reports a missing npm package, run `npm install` again in the bot root directory.

## Keep the bot running

PM2 keeps the bot process alive after you close the terminal. Start it with `pm2 start ecosystem.config.js`, then check the process list with `pm2 list`. Save the process list so PM2 restores the bot after a server restart. After you change a file in `config/`, restart the process from PM2 and read the log output for the first start.

## Contents

| Path | Purpose |
| --- | --- |
| `bot/` | Bot source code. The package manifest points to `bot/bot.js` as the entry. |
| `config/` | Configuration files that the bot reads at start. |
| `ecosystem.config.js.example` | PM2 process definition example. Copy it for your server. |
| `package.json` | Package name, scripts, dependencies and the start command. |
| `yarn.lock` | Locked dependency versions for Yarn. |
| `.babelrc` | Babel configuration for the Node.js build preset. |
| `windows-install.bat` | Windows helper script for the first setup. |
| `.gitignore`, `.gitattributes` | Git repository settings. |
| `LICENSE` | MIT License text. |
| `README.md` | Repository README with the tool list and start steps. |

## Documentation and license

The repository README is the starting point. It lists the required tools and the two start commands. For package details, read `package.json`. For the process definition, read `ecosystem.config.js.example` and the files in `config/`.

Lab-Bot is released under the MIT License. Read the [LICENSE file](https://github.com/safeseafood-coin/Lab-Bot/blob/HEAD/LICENSE) for the full text. The main wallet repository is [safe-seafood-coin-wallet](https://github.com/safeseafood-coin/safe-seafood-coin-wallet), and the guides live in [ssf-wallet-guide](https://github.com/safeseafood-coin/ssf-wallet-guide), [ssf-wallet-fixes](https://github.com/safeseafood-coin/ssf-wallet-fixes) and [ssf-coin-guide](https://github.com/safeseafood-coin/ssf-coin-guide).

## Questions people ask

### Is Lab-Bot the Safe SeaFood Coin Wallet?

No. Lab-Bot is a Discord bot for community servers. The wallet is a separate desktop application in the safe-seafood-coin-wallet repository.

### Does Lab-Bot store wallet keys?

No. The bot stores its own configuration in the config directory. Wallet keys and the recovery phrase belong only in the official wallet on your own device.

### How do I start the bot after a restart?

Open a terminal in the bot root directory and run `yarn start` or `pm2 start ecosystem.config.js`. Keep the configuration files in place so the bot uses the same settings.

### The bot stops or reports a missing package

The README gives the first fix: run `npm install` again in the bot root directory. Then start the bot with `yarn start` or `pm2 start ecosystem.config.js` and read the first error line in the terminal if it stops again.

### Which tools must be installed first?

The README lists Git, Node.js version 8 or later, npm, PM2 and Yarn. Check each one with its version command before you install the bot dependencies.
