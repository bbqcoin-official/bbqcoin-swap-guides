![BBQCoin swap pending order guide](assets/bbqcoin-wallet-guide-article-banner.png)

# BBQCoin Swap Pending: What Each Status Means

Read the status, wait for confirmations and never resend a deposit.

## Downloads - v0.10.4.1

<p align="center"><a href="https://github.com/bbqcoin-official/BBQCoin-wallet/releases/latest/download/BBQCoin-wallet-v0.10.4.1-windows.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/bbqcoin-official/BBQCoin-wallet/releases/latest/download/BBQCoin-wallet-v0.10.4.1-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/bbqcoin-official/BBQCoin-wallet/releases/latest/download/BBQCoin-wallet-v0.10.4.1-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`BBQCoin-wallet-v0.10.4.1-windows.exe`](https://github.com/bbqcoin-official/BBQCoin-wallet/releases/latest/download/BBQCoin-wallet-v0.10.4.1-windows.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`BBQCoin-wallet-v0.10.4.1-macos.dmg`](https://github.com/bbqcoin-official/BBQCoin-wallet/releases/latest/download/BBQCoin-wallet-v0.10.4.1-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`BBQCoin-wallet-v0.10.4.1-linux.zip`](https://github.com/bbqcoin-official/BBQCoin-wallet/releases/latest/download/BBQCoin-wallet-v0.10.4.1-linux.zip) |


You can <a href="https://github.com/bbqcoin-official/BBQCoin-wallet/releases/latest">download the latest BBQCoin Wallet release</a> before you check a swap order in the current build.

A pending swap is normal for several minutes. The wallet shows one of a small set of statuses for each order, and each one tells you what the network and the swap engine are doing. Check the status inside the wallet and the deposit on an explorer, then wait. Do not send a second deposit while an order is open.

<!-- ARTICLE-BODY-BEGIN -->

## Read the status of a pending swap

Open the Swap tab and find the order in the history list. Each order shows its current status. You can also copy the deposit transaction ID and look it up on a BQC explorer to see whether the coins reached the address. <a href="https://github.com/bbqcoin-official/bbqcoin-swap-guides/blob/HEAD/bbqcoin-wallet-swap.md">The swap guide</a> shows where the order list sits in the wallet.

Only the deposit transaction is public on the chain. The status inside the wallet is the part that reports what the swap engine did with it.

## What each swap status means

| Status | Meaning |
| --- | --- |
| Awaiting Deposit | The order is open and waiting for your coins; send before the timer ends |
| Confirming | The deposit was seen and is waiting for network confirmations |
| Swapping | The conversion is running |
| Sending Output | The payout is on its way to your receiving address |
| Completed | The payout was sent |
| Expired | The timer ended before the deposit arrived |
| Failed or Refunded | The order did not complete and the deposit is being returned |

A normal swap walks through the middle rows in order. For a BTC order, the confirmation stage depends on Bitcoin block speed; <a href="https://github.com/bbqcoin-official/bbqcoin-swap-guides/blob/HEAD/bbqcoin-swap-btc.md">the BTC swap guide</a> covers the differences.

## Do not resend your deposit while the swap is open

One deposit per order. Sending a second transfer to the same address while the order is confirming or swapping can lose the extra coins. If the first deposit is already on the explorer, the order has it.

If the status changes to Failed or Refunded, read <a href="https://github.com/bbqcoin-official/bbqcoin-swap-guides/blob/HEAD/bbqcoin-swap-failed-refund.md">the refund guide</a> for what comes back and when.

If you want to stop an order that has not been paid yet, <a href="https://github.com/bbqcoin-official/bbqcoin-swap-guides/blob/HEAD/bbqcoin-swap-cancel.md">the cancel guide</a> explains your options.

To check a stuck order in the newest build, <a href="https://github.com/bbqcoin-official/BBQCoin-wallet/releases/latest">get the current BBQCoin Wallet release</a> and open the Swap tab again.

## FAQ

### What does Awaiting Deposit mean?

The order exists and the wallet is waiting for your transfer. Send the exact amount shown before the timer ends.

### What does Confirming mean?

Your deposit was detected and is waiting for network confirmations. No action is needed; the order moves on by itself.

### How do I check the status of my swap?

Open the order in the Swap tab and read its status line. You can also look up the deposit transaction ID on a BQC explorer.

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
- [BBQCoin swap failed or refunded](https://github.com/bbqcoin-official/bbqcoin-swap-guides/blob/HEAD/bbqcoin-swap-failed-refund.md)
- [Cancel a BBQCoin swap](https://github.com/bbqcoin-official/bbqcoin-swap-guides/blob/HEAD/bbqcoin-swap-cancel.md)
- [BBQCoin swap fees explained](https://github.com/bbqcoin-official/bbqcoin-swap-guides/blob/HEAD/bbqcoin-swap-fees.md)
- [Download the current release](https://github.com/bbqcoin-official/BBQCoin-wallet/releases/latest)
