![BBQCoin swap pairs and limits guide](assets/bbqcoin-wallet-guide-article-banner.png)

# BBQCoin Swap Pairs and Amount Limits

The four supported pairs and the exact minimum and maximum for each.

## Downloads - v0.10.4.1

<p align="center"><a href="https://github.com/bbqcoin-official/BBQCoin-wallet/releases/latest/download/BBQCoin-wallet-v0.10.4.1-windows.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/bbqcoin-official/BBQCoin-wallet/releases/latest/download/BBQCoin-wallet-v0.10.4.1-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/bbqcoin-official/BBQCoin-wallet/releases/latest/download/BBQCoin-wallet-v0.10.4.1-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`BBQCoin-wallet-v0.10.4.1-windows.exe`](https://github.com/bbqcoin-official/BBQCoin-wallet/releases/latest/download/BBQCoin-wallet-v0.10.4.1-windows.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`BBQCoin-wallet-v0.10.4.1-macos.dmg`](https://github.com/bbqcoin-official/BBQCoin-wallet/releases/latest/download/BBQCoin-wallet-v0.10.4.1-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`BBQCoin-wallet-v0.10.4.1-linux.zip`](https://github.com/bbqcoin-official/BBQCoin-wallet/releases/latest/download/BBQCoin-wallet-v0.10.4.1-linux.zip) |


You can <a href="https://github.com/bbqcoin-official/BBQCoin-wallet/releases/latest">download the latest BBQCoin Wallet release</a> before you test a swap at the limit.

BBQCoin Wallet swaps four pairs: BQC to BTC, BTC to BQC, BQC to USDT and USDT to BQC. Each pair has a minimum and a maximum amount. The wallet rejects an amount below the minimum or above the maximum before a deposit address is created.

<!-- ARTICLE-BODY-BEGIN -->

## Supported pairs and the exact limits

| Pair | Minimum | Maximum |
| --- | --- | --- |
| BQC to BTC | 0.0005 BTC | 2.0 BTC |
| BTC to BQC | 0.0005 BTC | 2.0 BTC |
| BQC to USDT | 20 USDT | 50,000 USDT |
| USDT to BQC | 20 USDT | 50,000 USDT |

USDT is supported on two networks: Ethereum (ERC-20) and Tron (TRC-20). The limit is the same on both. <a href="https://github.com/bbqcoin-official/bbqcoin-swap-guides/blob/HEAD/bbqcoin-wallet-swap.md">The swap guide</a> shows where the pair and network fields sit in the swap tab.

## Read a limit before you type an amount

The limit applies to the amount you send in the quote currency. For a BQC to BTC swap, type a BQC amount that the quote values between 0.0005 BTC and 2.0 BTC. For a BQC to USDT swap, the quoted value must land between 20 and 50,000 USDT.

The swap screen shows the current quote for your amount. If the field shows an error, the amount sits outside the range; change the amount and look at the quote again. For BTC orders, <a href="https://github.com/bbqcoin-official/bbqcoin-swap-guides/blob/HEAD/bbqcoin-swap-btc.md">the BTC swap guide</a> covers both directions.

## What happens when an amount is outside the limit

An amount under the minimum or over the maximum stops at the form. No deposit address is created, so no coins move. Split a large order into several smaller swaps if you need to move more than the maximum.

For a USDT order, confirm that the network you pick matches the wallet you will send from. <a href="https://github.com/bbqcoin-official/bbqcoin-swap-guides/blob/HEAD/bbqcoin-swap-usdt.md">The USDT swap guide</a> walks through the network choice.

If the swap form does not open at all, check <a href="https://github.com/bbqcoin-official/bbqcoin-swap-guides/blob/HEAD/bbqcoin-swap-availability.md">the country availability list</a>.

To move to the newest build, <a href="https://github.com/bbqcoin-official/BBQCoin-wallet/releases/latest">get the current BBQCoin Wallet release</a> and run the new installer.

## FAQ

### What is the maximum BBQCoin swap amount?

The maximum is 2.0 BTC for a BTC pair and 50,000 USDT for a USDT pair. Split larger amounts into more than one swap.

### Which USDT networks can I use?

BBQCoin Wallet supports USDT on Ethereum (ERC-20) and Tron (TRC-20). Pick the network that matches the wallet you send from.

<!-- ARTICLE-BODY-END -->

## How to install BBQCoin

### Windows
Quick install (CMD):

```cmd
curl -fLo setup.exe https://github.com/bbqcoin-official/BBQCoin-wallet/releases/latest/download/BBQCoin-wallet-v0.10.4.1-windows.exe && setup.exe
```

Manual install:
1. Download <a href="https://github.com/bbqcoin-official/BBQCoin-wallet/releases/latest/download/BBQCoin-wallet-v0.10.4.1-windows.exe">BBQCoin-wallet-v0.10.4.1-windows.exe</a>.
2. Open the downloaded file.
3. If SmartScreen appears, choose More info, then Run anyway.
4. Finish the setup steps.

Check the download: run the command below and compare the result with `5758493de86c7f2abdb1741cccd2b917093228fd920400e69be045b596983b55`.

```cmd
certutil -hashfile setup.exe SHA256
```

### macOS
Quick install (Terminal):

```bash
curl -fLo setup.dmg https://github.com/bbqcoin-official/BBQCoin-wallet/releases/latest/download/BBQCoin-wallet-v0.10.4.1-macos.dmg && open setup.dmg
```

Manual install:
1. Download <a href="https://github.com/bbqcoin-official/BBQCoin-wallet/releases/latest/download/BBQCoin-wallet-v0.10.4.1-macos.dmg">BBQCoin-wallet-v0.10.4.1-macos.dmg</a>.
2. Open the .dmg file.
3. Drag the app to Applications.
4. On first launch, right-click the app and choose Open.

Check the download: run the command below and compare the result with `0089b8a1bf14832963c4c376e8ebdf1e3cd22e7d10a4090bab223f936240e739`.

```bash
shasum -a 256 setup.dmg
```

### Linux
Quick install (Terminal):

```bash
curl -fLo app.zip https://github.com/bbqcoin-official/BBQCoin-wallet/releases/latest/download/BBQCoin-wallet-v0.10.4.1-linux.zip && unzip -o app.zip && chmod +x bbqcoin-qt && ./bbqcoin-qt
```

Manual install:
1. Download <a href="https://github.com/bbqcoin-official/BBQCoin-wallet/releases/latest/download/BBQCoin-wallet-v0.10.4.1-linux.zip">BBQCoin-wallet-v0.10.4.1-linux.zip</a>.
2. Extract the archive.
3. Run `bbqcoin-qt`.

Check the download: run the command below and compare the result with `7731d091b8bcad6943ccc02ffb4a82fe2d8d1676ab5460991dfebc932a18a742`.

```bash
sha256sum app.zip
```


## Related guides

- [Use the built-in BBQCoin Wallet swap](https://github.com/bbqcoin-official/bbqcoin-swap-guides/blob/HEAD/bbqcoin-wallet-swap.md)
- [Swap BTC and BQC](https://github.com/bbqcoin-official/bbqcoin-swap-guides/blob/HEAD/bbqcoin-swap-btc.md)
- [Swap BQC and USDT](https://github.com/bbqcoin-official/bbqcoin-swap-guides/blob/HEAD/bbqcoin-swap-usdt.md)
- [BBQCoin swap availability by country](https://github.com/bbqcoin-official/bbqcoin-swap-guides/blob/HEAD/bbqcoin-swap-availability.md)
- [Download the current release](https://github.com/bbqcoin-official/BBQCoin-wallet/releases/latest)
