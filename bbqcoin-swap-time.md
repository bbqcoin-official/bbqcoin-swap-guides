![BBQCoin swap time guide](assets/bbqcoin-wallet-guide-article-banner.png)

# How Long a BBQCoin Swap Takes

What sets the clock on each stage and where delays come from.

## Downloads - v0.10.4.1

<p align="center"><a href="https://github.com/bbqcoin-official/BBQCoin-wallet/releases/latest/download/BBQCoin-wallet-v0.10.4.1-windows.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/bbqcoin-official/BBQCoin-wallet/releases/latest/download/BBQCoin-wallet-v0.10.4.1-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/bbqcoin-official/BBQCoin-wallet/releases/latest/download/BBQCoin-wallet-v0.10.4.1-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`BBQCoin-wallet-v0.10.4.1-windows.exe`](https://github.com/bbqcoin-official/BBQCoin-wallet/releases/latest/download/BBQCoin-wallet-v0.10.4.1-windows.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`BBQCoin-wallet-v0.10.4.1-macos.dmg`](https://github.com/bbqcoin-official/BBQCoin-wallet/releases/latest/download/BBQCoin-wallet-v0.10.4.1-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`BBQCoin-wallet-v0.10.4.1-linux.zip`](https://github.com/bbqcoin-official/BBQCoin-wallet/releases/latest/download/BBQCoin-wallet-v0.10.4.1-linux.zip) |


You can <a href="https://github.com/bbqcoin-official/BBQCoin-wallet/releases/latest">download the latest BBQCoin Wallet release</a> before you time a swap order.

A swap starts when you send the deposit and ends when the output is confirmed. The clock is set by the block time of the chain you send on and the chain you receive on. Most orders move through the statuses in minutes, and a fixed-rate quote holds its rate for 15 minutes from the moment it is created.

<!-- ARTICLE-BODY-BEGIN -->

## What sets the clock on a swap

Two networks do the work: the coin you send and the coin you receive. The deposit needs a block confirmation on its own chain, and the payout needs a block confirmation on its own chain. Network traffic adds to both waits.

The wallet updates the order status when each stage moves, so the order list is the easiest place to see progress. For a BTC order, <a href="https://github.com/bbqcoin-official/bbqcoin-swap-guides/blob/HEAD/bbqcoin-swap-btc.md">the BTC swap guide</a> explains how the Bitcoin confirmation stage fits in.

## Time the deposit against the order timer

The order form shows a timer for the deposit. Send the coins before it runs out; if the timer ends first, the order becomes Expired and the deposit is refunded when it arrives. A fixed-rate order keeps its quote for 15 minutes, so send early in that window.

A fixed rate costs nothing to lock and protects the payout amount. <a href="https://github.com/bbqcoin-official/bbqcoin-swap-guides/blob/HEAD/bbqcoin-swap-fixed-floating.md">The fixed rate guide</a> shows when to pick it over the floating rate.

## Why a swap can sit at Sending Output

Sending Output means the swap engine has sent your payout and the network has not confirmed it yet. That stage depends on the receiving chain's block time. Some swaps of that coin pair take longer than average.

You can check the payout transaction on an explorer with the receiving address. <a href="https://github.com/bbqcoin-official/bbqcoin-swap-guides/blob/HEAD/bbqcoin-swap-fees.md">The swap fee guide</a> explains the network fee that applies to each move.

For the newest status screens, <a href="https://github.com/bbqcoin-official/BBQCoin-wallet/releases/latest">get the current BBQCoin Wallet release</a> and open the Swap tab.

## FAQ

### How long does a BBQCoin swap take?

Most orders finish in minutes after the deposit confirms. The exact time depends on block speed on the coin you send and the coin you receive.

### Does a fixed rate swap finish faster?

No. The rate is locked for 15 minutes, but the transfer stages take the same time as a floating order.

### Why is my swap still saying Sending Output?

The payout is on its way and waiting for a block on the receiving chain. Check the receiving address on an explorer for the latest state.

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

- [Fixed rate and floating rate swaps](https://github.com/bbqcoin-official/bbqcoin-swap-guides/blob/HEAD/bbqcoin-swap-fixed-floating.md)
- [Track a pending BBQCoin swap](https://github.com/bbqcoin-official/bbqcoin-swap-guides/blob/HEAD/bbqcoin-swap-pending.md)
- [BBQCoin swap fees explained](https://github.com/bbqcoin-official/bbqcoin-swap-guides/blob/HEAD/bbqcoin-swap-fees.md)
- [Download the current release](https://github.com/bbqcoin-official/BBQCoin-wallet/releases/latest)
