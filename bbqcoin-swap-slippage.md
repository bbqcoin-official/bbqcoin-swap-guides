![BBQCoin swap slippage guide](assets/bbqcoin-wallet-guide-article-banner.png)

# BBQCoin Swap Slippage: What the Setting Does

The default 1.0% tolerance, the safe range and when to change it.

## Downloads - v0.10.4.1

<p align="center"><a href="https://github.com/bbqcoin-official/BBQCoin-wallet/releases/latest/download/BBQCoin-wallet-v0.10.4.1-windows.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/bbqcoin-official/BBQCoin-wallet/releases/latest/download/BBQCoin-wallet-v0.10.4.1-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/bbqcoin-official/BBQCoin-wallet/releases/latest/download/BBQCoin-wallet-v0.10.4.1-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`BBQCoin-wallet-v0.10.4.1-windows.exe`](https://github.com/bbqcoin-official/BBQCoin-wallet/releases/latest/download/BBQCoin-wallet-v0.10.4.1-windows.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`BBQCoin-wallet-v0.10.4.1-macos.dmg`](https://github.com/bbqcoin-official/BBQCoin-wallet/releases/latest/download/BBQCoin-wallet-v0.10.4.1-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`BBQCoin-wallet-v0.10.4.1-linux.zip`](https://github.com/bbqcoin-official/BBQCoin-wallet/releases/latest/download/BBQCoin-wallet-v0.10.4.1-linux.zip) |


You can <a href="https://github.com/bbqcoin-official/BBQCoin-wallet/releases/latest">download the latest BBQCoin Wallet release</a> so the slippage field is available in the swap form.

Slippage is the amount the swap rate is allowed to move between the quote and the moment the order executes. BBQCoin Wallet uses 1.0% by default and lets you set anything from 0.5% to 3.0%. If the rate moves further than your setting, the swap does not go through and the deposit comes back as a refund.

<!-- ARTICLE-BODY-BEGIN -->

## What the slippage setting measures

The swap form shows a quote based on the current rate. Between that quote and the settlement of your deposit, the rate can move a little. Slippage is the tolerance you allow for that move.

A tighter setting protects you from a worse rate. A wider setting lets an order complete in a fast market. With a fixed rate, the quote is locked for 15 minutes and the rate does not move inside that window, so the tolerance mostly matters for floating orders. The <a href="https://github.com/bbqcoin-official/bbqcoin-swap-guides/blob/HEAD/bbqcoin-swap-fixed-floating.md">fixed and floating rate guide</a> compares the two modes.

## Keep the default 1.0% for most swaps

Leave slippage at 1.0% for a normal order. It covers minor market movement without exposing you to a large rate change. Small orders on a calm market rarely move past that line.

The setting is shown before you confirm. Check it together with the fee lines listed in <a href="https://github.com/bbqcoin-official/bbqcoin-swap-guides/blob/HEAD/bbqcoin-swap-fees.md">the swap fee guide</a>, so you know both the tolerance and the total cost before you sign.

## Raise or lower slippage with care

Raise slippage above 1.0% only when the market is moving fast and an earlier swap did not complete. A wider tolerance means a larger possible rate change is accepted. Lower it toward 0.5% when you want the smallest accepted move, and accept that the order can fail and refund more often.

If an order does not complete, the status shows in the wallet. <a href="https://github.com/bbqcoin-official/bbqcoin-swap-guides/blob/HEAD/bbqcoin-swap-pending.md">The pending swap guide</a> explains every status.

To try the swap form with the current defaults, <a href="https://github.com/bbqcoin-official/BBQCoin-wallet/releases/latest">get the current BBQCoin Wallet release</a> and open the Swap tab.

## FAQ

### What slippage should I use?

Keep the default 1.0% for most swaps. Raise it only in a fast market or after an order failed to complete.

### What happens if the rate moves past my slippage?

The swap does not proceed at the worse rate. The deposit is refunded to your refund address, minus the network fee.

### Does slippage apply to a fixed rate swap?

No. A fixed rate holds its quote for 15 minutes, so the rate does not move inside that window. Slippage is there for floating orders.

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
- [BBQCoin swap fees explained](https://github.com/bbqcoin-official/bbqcoin-swap-guides/blob/HEAD/bbqcoin-swap-fees.md)
- [Track a pending BBQCoin swap](https://github.com/bbqcoin-official/bbqcoin-swap-guides/blob/HEAD/bbqcoin-swap-pending.md)
- [Download the current release](https://github.com/bbqcoin-official/BBQCoin-wallet/releases/latest)
