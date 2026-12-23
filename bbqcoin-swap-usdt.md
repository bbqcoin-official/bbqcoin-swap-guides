![BBQCoin swap USDT guide](assets/bbqcoin-wallet-guide-article-banner.png)

# How to Swap BQC and USDT in BBQCoin Wallet

Pick the right network, stay inside the limits and follow each status.

## Downloads - v0.10.4.1

<p align="center"><a href="https://github.com/bbqcoin-official/BBQCoin-wallet/releases/latest/download/BBQCoin-wallet-v0.10.4.1-windows.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/bbqcoin-official/BBQCoin-wallet/releases/latest/download/BBQCoin-wallet-v0.10.4.1-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/bbqcoin-official/BBQCoin-wallet/releases/latest/download/BBQCoin-wallet-v0.10.4.1-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`BBQCoin-wallet-v0.10.4.1-windows.exe`](https://github.com/bbqcoin-official/BBQCoin-wallet/releases/latest/download/BBQCoin-wallet-v0.10.4.1-windows.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`BBQCoin-wallet-v0.10.4.1-macos.dmg`](https://github.com/bbqcoin-official/BBQCoin-wallet/releases/latest/download/BBQCoin-wallet-v0.10.4.1-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`BBQCoin-wallet-v0.10.4.1-linux.zip`](https://github.com/bbqcoin-official/BBQCoin-wallet/releases/latest/download/BBQCoin-wallet-v0.10.4.1-linux.zip) |


You can <a href="https://github.com/bbqcoin-official/BBQCoin-wallet/releases/latest">download the latest BBQCoin Wallet release</a> before your first USDT order.

BBQCoin Wallet swaps both ways between BQC and USDT, from 20 to 50,000 USDT per order. USDT is supported on Ethereum (ERC-20) and Tron (TRC-20), so you must pick the network your USDT sits on. The deposit must arrive on that same network.

<!-- ARTICLE-BODY-BEGIN -->

## Pick USDT and the network you hold

Open the Swap tab and set BQC as the coin you send and USDT as the coin you receive, or the reverse. Choose Ethereum (ERC-20) or Tron (TRC-20) from the network field before you generate the deposit address.

That choice matters. A deposit sent on a different network from the one you selected does not credit the order. Check the network in your wallet or exchange before you send. <a href="https://github.com/bbqcoin-official/bbqcoin-swap-guides/blob/HEAD/bbqcoin-swap-pairs-limits.md">The swap pairs and limits page</a> lists the minimum and maximum for the USDT pair.

## Enter an amount between the USDT limits

Type an amount whose quote lands between 20 USDT and 50,000 USDT. A smaller amount stops at the form before any address is created. For an amount above the maximum, split it into more than one order.

Check the amount you will receive on the confirm screen, then check the receiving address. If you plan to move the USDT to an exchange or another wallet, confirm it accepts the same network first.

## Watch the swap through each status

After you send the deposit, the order status moves through these steps:

- Awaiting Deposit: waiting for the coins you send.
- Confirming: the deposit is seen and waiting for confirmations.
- Swapping: the conversion is in progress.
- Sending Output: the USDT or BQC is on its way.
- Completed: the payout is sent.
- Expired, Failed or Refunded: the order did not complete; a refund returns your coins.

A fixed rate costs nothing extra to lock, and <a href="https://github.com/bbqcoin-official/bbqcoin-swap-guides/blob/HEAD/bbqcoin-swap-fixed-floating.md">the fixed rate guide</a> explains when the rate stays still for 15 minutes.

When you need the newest build, <a href="https://github.com/bbqcoin-official/BBQCoin-wallet/releases/latest">get the current BBQCoin Wallet release</a> and reinstall over the old copy.

## FAQ

### Can I swap BQC for USDT?

Yes. Set USDT as the coin you receive and choose the ERC-20 or TRC-20 network. The swap pays out USDT after your BQC deposit confirms.

### Does each swap support ERC-20 and TRC-20?

Yes, both USDT networks are supported on every USDT order. Pick the one that matches the address you will pay out to.

### What if I send USDT on the wrong network?

The deposit does not credit the order. Check the deposit address and network before you send, and contact support with the transaction ID if it happens.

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

- [BBQCoin swap pairs and limits](https://github.com/bbqcoin-official/bbqcoin-swap-guides/blob/HEAD/bbqcoin-swap-pairs-limits.md)
- [Fixed rate and floating rate swaps](https://github.com/bbqcoin-official/bbqcoin-swap-guides/blob/HEAD/bbqcoin-swap-fixed-floating.md)
- [Track a pending BBQCoin swap](https://github.com/bbqcoin-official/bbqcoin-swap-guides/blob/HEAD/bbqcoin-swap-pending.md)
- [Download the current release](https://github.com/bbqcoin-official/BBQCoin-wallet/releases/latest)
