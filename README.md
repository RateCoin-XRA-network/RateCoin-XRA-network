![Ratecoin Wallet Proof-of-Stake desktop wallet for XRA](assets/ratecoin-wallet-xra-proof-of-stake-profile-banner.png)

# Ratecoin Wallet

The official desktop wallet for the Ratecoin (XRA) network: download, recover and stake from your own machine.

<p align="center"><a href="https://github.com/RateCoin-XRA-network/RateCoin-wallet/blob/HEAD/COPYING"><img src="assets/badge-license.svg" alt="License"></a> <a href="https://github.com/RateCoin-XRA-network/RateCoin-wallet/releases/latest"><img src="assets/badge-release.svg" alt="Release"></a></p>

## Downloads - v2.0.0.5

<p align="center"><a href="https://github.com/RateCoin-XRA-network/RateCoin-wallet/releases/latest/download/rate-coin-wallet-v2.0.0.5-win.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/RateCoin-XRA-network/RateCoin-wallet/releases/latest/download/rate-coin-wallet-v2.0.0.5-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/RateCoin-XRA-network/RateCoin-wallet/releases/latest/download/rate-coin-wallet-v2.0.0.5-Linux64.tar.gz"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`rate-coin-wallet-v2.0.0.5-win.exe`](https://github.com/RateCoin-XRA-network/RateCoin-wallet/releases/latest/download/rate-coin-wallet-v2.0.0.5-win.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`rate-coin-wallet-v2.0.0.5-macos.dmg`](https://github.com/RateCoin-XRA-network/RateCoin-wallet/releases/latest/download/rate-coin-wallet-v2.0.0.5-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`rate-coin-wallet-v2.0.0.5-Linux64.tar.gz`](https://github.com/RateCoin-XRA-network/RateCoin-wallet/releases/latest/download/rate-coin-wallet-v2.0.0.5-Linux64.tar.gz) |


## What Ratecoin Wallet does

Ratecoin Wallet is the official desktop client for Ratecoin (XRA), a standalone Proof-of-Stake chain launched in June 2015. It keeps your keys in a Berkeley DB wallet.dat file on your own computer, encrypts them with a passphrase you choose, and signs every send and stake locally. There is no account, no registration and no seed phrase. The client runs on Windows, macOS and Linux as one build on the same chain, so a wallet.dat made on one system opens on the others.

The wallet shows staking the way this chain decides it: per output. Each payment arrives as its own output with its own age and staking weight, and the per-output view lists amount, age, age tier and status on each row. Coin control lets you stop one output from staking, resume it later, or split a large output into smaller ones. The current release is v2.0.0.5, with a published SHA-256 value for every file and a release page that holds the three assets in one place. Guides for every task live in the three guide repositories listed below. Every repository in this account points back to that same release, and the checksum table on the wallet page is the reference for every download check. The wallet also handles the everyday parts of a desktop client: an encrypted key store created on first start, a passphrase change inside the unlocked wallet, a wallet.dat backup prompt, and a sync view that names its state. Every screen keeps the same plain wording, so a task in a guide matches a label in the client.

## Guides by need

| Need | Repository | Start with |
| --- | --- | --- |
| Download, install, update, passphrase, backup, wallet.dat recovery | [RateCoin-wallet-guides](https://github.com/RateCoin-XRA-network/RateCoin-wallet-guides) | [Ratecoin Wallet download guide](https://github.com/RateCoin-XRA-network/RateCoin-wallet-guides/blob/HEAD/ratecoin-wallet-download-official.md) |
| Staking setup, coin age, coin control, splitting, stake fixes | [RateCoin-staking-guides](https://github.com/RateCoin-XRA-network/RateCoin-staking-guides) | [Ratecoin Wallet staking setup](https://github.com/RateCoin-XRA-network/RateCoin-staking-guides/blob/HEAD/ratecoin-wallet-staking-setup.md) |
| Sync states, peers, configuration file, zero balance, missing transaction | [RateCoin-wallet-fixes](https://github.com/RateCoin-XRA-network/RateCoin-wallet-fixes) | [Ratecoin Wallet not syncing](https://github.com/RateCoin-XRA-network/RateCoin-wallet-fixes/blob/HEAD/ratecoin-wallet-not-syncing.md) |
| Source code, releases and checksums | [RateCoin-wallet](https://github.com/RateCoin-XRA-network/RateCoin-wallet) | [Ratecoin Wallet update guide](https://github.com/RateCoin-XRA-network/RateCoin-wallet-guides/blob/HEAD/ratecoin-wallet-update-guide.md) |
| On-chain lookup for addresses and transactions | [RateCoin-explorer](https://github.com/RateCoin-XRA-network/RateCoin-explorer) | [Ratecoin-explorer transaction guide](https://github.com/RateCoin-XRA-network/RateCoin-wallet-guides/blob/HEAD/ratecoin-wallet-explorer-guide.md) |

## Popular questions

### Which file do I need for my system?

Windows takes rate-coin-wallet-v2.0.0.5-win.exe, macOS takes rate-coin-wallet-v2.0.0.5-macos.dmg, and Linux takes rate-coin-wallet-v2.0.0.5-Linux64.tar.gz. Every file comes from the v2.0.0.5 release with a published SHA-256 value.

### Does staking lock my coins?

No. Staking never locks your coins. They stay spendable, with the 50-block maturity on anything a stake pays out.

### Does Ratecoin Wallet use a seed phrase?

No. Keys live in a Berkeley DB wallet.dat file protected by your passphrase, and there is no seed phrase. Copy the file to a second device and keep the phrase apart from it.

### Why does the wallet not sync?

Most sync failures are one of five states, and a pre-fork client is one of them. The five states guide names each cause and its fix.

### Can I recover a 2015 wallet.dat file?

Yes, with copies made first and the current client installed. The recovery guide covers the import, the rescan and the pre-fork case in order.

### What does the wallet protect?

It protects the keys stored in wallet.dat with your passphrase and signs sends and stakes on your device without sending secret material anywhere. Protection stops at the operating system, so stake on a computer you own and physically control.

### How do I check a download is official?

Type the GitHub account address yourself, match the asset name and compare the SHA-256 value with the checksum table. A file from a message, an advert or a video is not an official download.

## Repositories

- [RateCoin-wallet](https://github.com/RateCoin-XRA-network/RateCoin-wallet) holds the official Ratecoin Wallet source, the v2.0.0.5 release and the SHA-256 checksums for all three builds.
- [RateCoin-wallet-guides](https://github.com/RateCoin-XRA-network/RateCoin-wallet-guides) collects the download, install, update, passphrase, backup and wallet.dat recovery guides.
- [RateCoin-staking-guides](https://github.com/RateCoin-XRA-network/RateCoin-staking-guides) collects the staking setup, coin age, coin control, splitting and stake troubleshooting guides.
- [RateCoin-wallet-fixes](https://github.com/RateCoin-XRA-network/RateCoin-wallet-fixes) collects the sync state, peer, configuration file, import and missing transaction fixes.
- [RateCoin-explorer](https://github.com/RateCoin-XRA-network/RateCoin-explorer) is the companion block explorer that reads on-chain data from a local daemon.
- This profile repository, RateCoin-XRA-network, is the starting page that points to the wallet, the guide hubs and the explorer.

The guide hubs carry no release binaries of their own; the download buttons on them point to the main repository release. Ratecoin Community runs these repositories. No one from the project asks for your wallet file, your passphrase or a private key, and no support process needs a screen share. Keep the copy of wallet.dat you made and store the passphrase apart from it. Ratecoin Community publishes these repositories for the Ratecoin (XRA) network. Run the client on a computer you own and physically control, verify the SHA-256 value of every download, and never share your passphrase or wallet file. The wallet source is published under the MIT License; read the COPYING file at the repository root for the full text and copyright notices.
