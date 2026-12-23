![BBQCoin swap country availability guide](assets/bbqcoin-wallet-guide-article-banner.png)

# BBQCoin Swap Availability by Country

Where the swap works, where it is blocked and what still works there.

## Downloads - v0.10.4.1

<p align="center"><a href="https://github.com/bbqcoin-official/BBQCoin-wallet/releases/latest/download/BBQCoin-wallet-v0.10.4.1-windows.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/bbqcoin-official/BBQCoin-wallet/releases/latest/download/BBQCoin-wallet-v0.10.4.1-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/bbqcoin-official/BBQCoin-wallet/releases/latest/download/BBQCoin-wallet-v0.10.4.1-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`BBQCoin-wallet-v0.10.4.1-windows.exe`](https://github.com/bbqcoin-official/BBQCoin-wallet/releases/latest/download/BBQCoin-wallet-v0.10.4.1-windows.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`BBQCoin-wallet-v0.10.4.1-macos.dmg`](https://github.com/bbqcoin-official/BBQCoin-wallet/releases/latest/download/BBQCoin-wallet-v0.10.4.1-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`BBQCoin-wallet-v0.10.4.1-linux.zip`](https://github.com/bbqcoin-official/BBQCoin-wallet/releases/latest/download/BBQCoin-wallet-v0.10.4.1-linux.zip) |


You can <a href="https://github.com/bbqcoin-official/BBQCoin-wallet/releases/latest">download the latest BBQCoin Wallet release</a> anywhere the desktop wallet runs.

The BBQCoin Wallet swap is not offered in a set of restricted countries and regions. The desktop wallet itself works worldwide, and the location check runs at the swap layer when you start a new order. Countries outside that list can open the swap form, pick a pair and confirm an order as usual.

<!-- ARTICLE-BODY-BEGIN -->

## Countries where the swap is blocked

The swap is not available in the following countries and regions:

- United States
- United Kingdom
- North Korea
- Iran
- Syria
- Cuba
- Russia
- Belarus
- Crimea, Donetsk and Luhansk

A new swap order is refused when your location is on this list. The <a href="https://github.com/bbqcoin-official/bbqcoin-swap-guides/blob/HEAD/bbqcoin-swap-pairs-limits.md">swap pairs and limits page</a> describes the four pairs and the amounts each one accepts.

## Use the wallet where the swap is limited

Outside the swap, the wallet keeps working in a restricted country. You can create or restore a wallet, hold BQC, send a transaction and check your balance. The built-in swap is the only part that is blocked.

If the swap form does not open, the wallet itself is still safe to use. Read <a href="https://github.com/bbqcoin-official/bbqcoin-wallet-guides/blob/HEAD/bbqcoin-what-is.md">the BBQCoin explainer</a> for what the network and the wallet cover, and keep your recovery phrase offline so the wallet can be restored anywhere.

## Why the location check runs at the swap layer

The location check runs when you create a new order, not when you install the app. The project states that it does not log your IP address or link it to the wallet addresses. That keeps the swap rule separate from the wallet itself, which is a plain desktop app for the BQC network.

The <a href="https://github.com/bbqcoin-official/bbqcoin-swap-guides/blob/HEAD/bbqcoin-wallet-swap.md">swap guide</a> walks through the form, the rate modes and the confirm screen if your country is allowed.

Before you try a small order, <a href="https://github.com/bbqcoin-official/BBQCoin-wallet/releases/latest">get the current BBQCoin Wallet release</a> and open the Swap tab.

## FAQ

### Can I use the BBQCoin swap from the United States?

No. The United States is on the restricted list, so a new swap order is refused there.

### Can I use the wallet in a restricted country?

Yes. Holding BQC and sending transactions work anywhere, and only the built-in swap is blocked.

### Why is the swap disabled in my country?

The swap is limited to countries outside the restricted list. The wallet checks the location when you start a new order.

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
- [BBQCoin swap pairs and limits](https://github.com/bbqcoin-official/bbqcoin-swap-guides/blob/HEAD/bbqcoin-swap-pairs-limits.md)
- [Is BBQCoin Wallet safe and legit](https://github.com/bbqcoin-official/bbqcoin-security-guides/blob/HEAD/bbqcoin-wallet-safe-legit.md)
- [Download the current release](https://github.com/bbqcoin-official/BBQCoin-wallet/releases/latest)
