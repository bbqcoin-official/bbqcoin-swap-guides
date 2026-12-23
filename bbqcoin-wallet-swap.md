![BBQCoin Wallet swap guide](assets/bbqcoin-wallet-guide-article-banner.png)

# How the Built-In BBQCoin Wallet Swap Works

Swap BQC for BTC or USDT, or the other way, inside the wallet.

## Downloads - v0.10.4.1

<p align="center"><a href="https://github.com/bbqcoin-official/BBQCoin-wallet/releases/latest/download/BBQCoin-wallet-v0.10.4.1-windows.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/bbqcoin-official/BBQCoin-wallet/releases/latest/download/BBQCoin-wallet-v0.10.4.1-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/bbqcoin-official/BBQCoin-wallet/releases/latest/download/BBQCoin-wallet-v0.10.4.1-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`BBQCoin-wallet-v0.10.4.1-windows.exe`](https://github.com/bbqcoin-official/BBQCoin-wallet/releases/latest/download/BBQCoin-wallet-v0.10.4.1-windows.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`BBQCoin-wallet-v0.10.4.1-macos.dmg`](https://github.com/bbqcoin-official/BBQCoin-wallet/releases/latest/download/BBQCoin-wallet-v0.10.4.1-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`BBQCoin-wallet-v0.10.4.1-linux.zip`](https://github.com/bbqcoin-official/BBQCoin-wallet/releases/latest/download/BBQCoin-wallet-v0.10.4.1-linux.zip) |


You can <a href="https://github.com/bbqcoin-official/BBQCoin-wallet/releases/latest">download the latest BBQCoin Wallet release</a> to see the swap screen in the current build.

The BBQCoin Wallet swap is a built-in exchange for four pairs: BQC to BTC, BTC to BQC, BQC to USDT and USDT to BQC. You enter the amount, pick a rate mode, review the amount you will receive and confirm. The coins leave your wallet only after you confirm the order.

<!-- ARTICLE-BODY-BEGIN -->

## Check your country before you open the swap

The desktop wallet works anywhere, but the swap feature is limited to countries outside a restricted list. The order form rejects a new swap when your location is on that list. The block is checked when you create an order, and the wallet does not log your IP address or link it to your wallet addresses.

Read the full list in <a href="https://github.com/bbqcoin-official/bbqcoin-swap-guides/blob/HEAD/bbqcoin-swap-availability.md">the swap availability guide</a> before you try a small order. If your country is on the list, the wallet and the 12-word recovery phrase still work for holding and sending BQC.

## Set the pair, amount and network

Open the Swap tab in BBQCoin Wallet. Choose what you send and what you receive, then enter the amount. For USDT, choose Ethereum (ERC-20) or Tron (TRC-20) before you generate the deposit address; the network must match the wallet you hold USDT in.

Before you confirm, compare the minimum and maximum for the pair in <a href="https://github.com/bbqcoin-official/bbqcoin-swap-guides/blob/HEAD/bbqcoin-swap-pairs-limits.md">the swap pairs and limits page</a>. Enter the refund address you control when the form asks for one.

## Read the confirm screen before you confirm

The confirm screen shows the amount you send, the network fee, the 0.5% swap fee and the amount you receive. <a href="https://github.com/bbqcoin-official/bbqcoin-swap-guides/blob/HEAD/bbqcoin-swap-fees.md">The swap fee guide</a> explains each line so you can check the total. Both the refund address and the receiving address lock when you create the swap and cannot be changed later.

The wallet sends your coins only after you confirm. A swap to USDT needs one extra choice: <a href="https://github.com/bbqcoin-official/bbqcoin-swap-guides/blob/HEAD/bbqcoin-swap-usdt.md">the USDT swap guide</a> shows how the ERC-20 and TRC-20 option changes the deposit step.

Before your first order, install <a href="https://github.com/bbqcoin-official/BBQCoin-wallet/releases/latest">the current BBQCoin Wallet release</a> and open the Swap tab.

## FAQ

### What is the BBQCoin swap?

It is the exchange screen built into BBQCoin Wallet. It converts BQC to BTC or USDT, and either back to BQC.

### Can I change the receiving address after the swap is created?

No. The receiving address is fixed when the swap is created. Check it on the confirm screen before you continue.

### Can BBQCoin Wallet reverse a transaction sent to the wrong address?

No. A chain transaction cannot be reversed. Confirm every address before you send.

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

- [BBQCoin swap fees explained](https://github.com/bbqcoin-official/bbqcoin-swap-guides/blob/HEAD/bbqcoin-swap-fees.md)
- [BBQCoin swap pairs and limits](https://github.com/bbqcoin-official/bbqcoin-swap-guides/blob/HEAD/bbqcoin-swap-pairs-limits.md)
- [Track a pending BBQCoin swap](https://github.com/bbqcoin-official/bbqcoin-swap-guides/blob/HEAD/bbqcoin-swap-pending.md)
- [BBQCoin swap availability by country](https://github.com/bbqcoin-official/bbqcoin-swap-guides/blob/HEAD/bbqcoin-swap-availability.md)
- [Download the current release](https://github.com/bbqcoin-official/BBQCoin-wallet/releases/latest)
