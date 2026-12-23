![BBQCoin swap fees guide](assets/bbqcoin-wallet-guide-article-banner.png)

# BBQCoin Swap Fees: 0.5% Plus the Network Fee

The three costs in each swap and where to see them before you confirm.

## Downloads - v0.10.4.1

<p align="center"><a href="https://github.com/bbqcoin-official/BBQCoin-wallet/releases/latest/download/BBQCoin-wallet-v0.10.4.1-windows.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/bbqcoin-official/BBQCoin-wallet/releases/latest/download/BBQCoin-wallet-v0.10.4.1-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/bbqcoin-official/BBQCoin-wallet/releases/latest/download/BBQCoin-wallet-v0.10.4.1-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`BBQCoin-wallet-v0.10.4.1-windows.exe`](https://github.com/bbqcoin-official/BBQCoin-wallet/releases/latest/download/BBQCoin-wallet-v0.10.4.1-windows.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`BBQCoin-wallet-v0.10.4.1-macos.dmg`](https://github.com/bbqcoin-official/BBQCoin-wallet/releases/latest/download/BBQCoin-wallet-v0.10.4.1-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`BBQCoin-wallet-v0.10.4.1-linux.zip`](https://github.com/bbqcoin-official/BBQCoin-wallet/releases/latest/download/BBQCoin-wallet-v0.10.4.1-linux.zip) |


You can <a href="https://github.com/bbqcoin-official/BBQCoin-wallet/releases/latest">download the latest BBQCoin Wallet release</a> so the fee lines on the confirm screen match this guide.

A BBQCoin swap carries the 0.5% swap fee, the network fee paid to the blockchain and the spread already inside the quoted rate. The confirm screen lists each one before you send. A fixed-rate quote puts the rate on hold for 15 minutes, so the spread is fixed within that window.

<!-- ARTICLE-BODY-BEGIN -->

## What the 0.5% swap fee covers

The swap fee is 0.5% of the swap amount. It covers the conversion service that builds the order and sends the output. The confirm screen shows it as its own line, separate from the amount you send.

Nothing is added after the swap is created. Read the confirm screen once more before you sign, and compare the amount sent with the amount received.

## Who pays the network fee

The network fee is the miner fee that the blockchain charges to move coins. You pay it on the deposit and sometimes again on the payout, and it is paid to the network, not to the swap service. The amount moves with network traffic, so it can be higher at busy times.

When a swap fails and is refunded, the outgoing network fee is taken from the refund. <a href="https://github.com/bbqcoin-official/bbqcoin-swap-guides/blob/HEAD/bbqcoin-swap-failed-refund.md">The failed swap refund guide</a> shows how the net amount is calculated.

## Where to see every cost before you confirm

Open the confirm screen for a small test order and read these lines:

- Amount you send.
- Network fee.
- 0.5% swap fee.
- Final amount you receive.

The final line already reflects the quoted rate, which includes the spread. Slippage works a little differently: <a href="https://github.com/bbqcoin-official/bbqcoin-swap-guides/blob/HEAD/bbqcoin-swap-slippage.md">the slippage guide</a> explains the 1.0% default and when to raise it.

If you want a rate that cannot move for 15 minutes, <a href="https://github.com/bbqcoin-official/bbqcoin-swap-guides/blob/HEAD/bbqcoin-swap-fixed-floating.md">the fixed rate guide</a> shows what the fixed quote holds and what the floating quote does.

Before you test a small order, <a href="https://github.com/bbqcoin-official/BBQCoin-wallet/releases/latest">get the current BBQCoin Wallet release</a> from the project account.

## FAQ

### Who pays the network fee on a BBQCoin swap?

You do. The network fee is part of the swap and is shown on the confirm screen along with the 0.5% swap fee.

### Is the 0.5% swap fee the only cost?

No. The swap fee covers the conversion, and the network fee goes to the blockchain. The quote also includes a spread.

### Is there a hidden spread in the rate?

No. The spread is built into the rate you see on screen and is not added as a separate fee later. The final line shows the amount you receive after it.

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

- [BBQCoin swap slippage settings](https://github.com/bbqcoin-official/bbqcoin-swap-guides/blob/HEAD/bbqcoin-swap-slippage.md)
- [Fixed rate and floating rate swaps](https://github.com/bbqcoin-official/bbqcoin-swap-guides/blob/HEAD/bbqcoin-swap-fixed-floating.md)
- [BBQCoin swap pairs and limits](https://github.com/bbqcoin-official/bbqcoin-swap-guides/blob/HEAD/bbqcoin-swap-pairs-limits.md)
- [Download the current release](https://github.com/bbqcoin-official/BBQCoin-wallet/releases/latest)
