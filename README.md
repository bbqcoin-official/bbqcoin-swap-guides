![BBQCoin Wallet swap guides](assets/bbqcoin-wallet-guides-hub-banner.png)

# BBQCoin swap guides: BQC to BTC and USDT in the desktop wallet

How the built-in swap works, what it costs and what to do at each status.

<p align="center"><a href="https://github.com/bbqcoin-official/BBQCoin-wallet/blob/HEAD/LICENSE"><img src="assets/badge-license.svg" alt="License"></a> <a href="https://github.com/bbqcoin-official/BBQCoin-wallet/releases/latest"><img src="assets/badge-release.svg" alt="Release"></a></p>

## Downloads - v0.10.4.1

<p align="center"><a href="https://github.com/bbqcoin-official/BBQCoin-wallet/releases/latest/download/BBQCoin-wallet-v0.10.4.1-windows.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/bbqcoin-official/BBQCoin-wallet/releases/latest/download/BBQCoin-wallet-v0.10.4.1-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/bbqcoin-official/BBQCoin-wallet/releases/latest/download/BBQCoin-wallet-v0.10.4.1-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`BBQCoin-wallet-v0.10.4.1-windows.exe`](https://github.com/bbqcoin-official/BBQCoin-wallet/releases/latest/download/BBQCoin-wallet-v0.10.4.1-windows.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`BBQCoin-wallet-v0.10.4.1-macos.dmg`](https://github.com/bbqcoin-official/BBQCoin-wallet/releases/latest/download/BBQCoin-wallet-v0.10.4.1-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`BBQCoin-wallet-v0.10.4.1-linux.zip`](https://github.com/bbqcoin-official/BBQCoin-wallet/releases/latest/download/BBQCoin-wallet-v0.10.4.1-linux.zip) |


> Run the swap in the current desktop release: https://github.com/bbqcoin-official/BBQCoin-wallet/releases/latest.

## What this guide collection covers

This repository holds 12 guides for the swap built into BBQCoin Wallet. The swap converts between BQC, BTC and USDT inside the desktop app, with four pairs: BQC to BTC, BTC to BQC, BQC to USDT and USDT to BQC. USDT is supported on Ethereum (ERC-20) and Tron (TRC-20). Before you open the swap form, the guides answer the questions that decide the outcome: which countries can use the swap, which pairs and amounts the form accepts, what the 0.5% service fee and network fee add up to, and whether a fixed or a floating rate fits your timing.

The second half of the collection handles the order itself. Every swap moves through the same statuses: Awaiting Deposit, Confirming, Swapping, Sending Output, Completed, Expired, Failed or Refunded. The guides explain what each status means, why you never send a second deposit to the same order, how long a swap takes, how a refund returns to your refund address and how to stop an unpaid order from becoming a mess. Each guide starts with a short answer, then the steps, then the next action.

The swap is a conversion screen inside the wallet, not a trading platform. The confirm screen lists the amount you send, the network fee, the 0.5% swap fee and the amount you receive. The receiving address and the refund address lock when the order is created, so check both before you confirm. For the install files of the desktop wallet, use the download block above.

## Understand the swap before your first order

- The [swap guide](https://github.com/bbqcoin-official/bbqcoin-swap-guides/blob/HEAD/bbqcoin-wallet-swap.md) walks through the whole order form: the country check, the pair and amount fields, the confirm screen and the addresses that lock at creation.
- The [swap fees guide](https://github.com/bbqcoin-official/bbqcoin-swap-guides/blob/HEAD/bbqcoin-swap-fees.md) explains the 0.5% service fee, who pays the network fee and the spread that already sits inside the quoted rate.
- The [pairs and limits guide](https://github.com/bbqcoin-official/bbqcoin-swap-guides/blob/HEAD/bbqcoin-swap-pairs-limits.md) lists the exact minimum and maximum for all four pairs, from 0.0005 to 2.0 BTC and from 20 to 50,000 USDT.
- The [USDT swap guide](https://github.com/bbqcoin-official/bbqcoin-swap-guides/blob/HEAD/bbqcoin-swap-usdt.md) explains how to pick Ethereum (ERC-20) or Tron (TRC-20) before the deposit address is generated.
- The [BTC swap guide](https://github.com/bbqcoin-official/bbqcoin-swap-guides/blob/HEAD/bbqcoin-swap-btc.md) covers both directions between BTC and BQC and how the Bitcoin confirmation stage fits the order.
- The [country availability guide](https://github.com/bbqcoin-official/bbqcoin-swap-guides/blob/HEAD/bbqcoin-swap-availability.md) lists the restricted countries and regions and what still works in the wallet there.

## Choose a rate and keep the order on track

- The [fixed and floating rate guide](https://github.com/bbqcoin-official/bbqcoin-swap-guides/blob/HEAD/bbqcoin-swap-fixed-floating.md) compares the floating quote that refreshes every 30 seconds with the fixed quote that holds for 15 minutes.
- The [slippage guide](https://github.com/bbqcoin-official/bbqcoin-swap-guides/blob/HEAD/bbqcoin-swap-slippage.md) explains the 1.0% default, the 0.5% to 3.0% range and when to move it.
- The [pending swap guide](https://github.com/bbqcoin-official/bbqcoin-swap-guides/blob/HEAD/bbqcoin-swap-pending.md) explains each order status and why one deposit per order is the rule.
- The [swap time guide](https://github.com/bbqcoin-official/bbqcoin-swap-guides/blob/HEAD/bbqcoin-swap-time.md) shows what sets the clock on each stage and why Sending Output can take a while.
- The [refund guide](https://github.com/bbqcoin-official/bbqcoin-swap-guides/blob/HEAD/bbqcoin-swap-failed-refund.md) explains what Failed or Refunded means, where the money goes and how long the refund takes.
- The [cancel guide](https://github.com/bbqcoin-official/bbqcoin-swap-guides/blob/HEAD/bbqcoin-swap-cancel.md) explains which orders you can still stop and what to do once the deposit is on the network.

## Symptom and next step

| What you see | Guide to open first |
| --- | --- |
| The swap form does not open | Country availability guide |
| The amount field shows an error | Pairs and limits guide |
| The order says Awaiting Deposit | Pending swap guide, then send the exact amount before the timer ends |
| The order says Confirming | Pending swap guide, and do not resend the deposit |
| I cannot see the amount I will receive | Swap fees guide and the swap guide |
| The order went past the 15 minute fixed rate | Refund guide |
| The refund is smaller than expected | Refund guide and the swap fees guide |
| I sent USDT on the wrong network | USDT swap guide, then contact support with the transaction ID |

## Questions people ask

### Which pairs can I swap in BBQCoin Wallet?

The wallet swaps BQC with BTC in both directions and BQC with USDT in both directions. USDT works on Ethereum (ERC-20) and Tron (TRC-20), and the [pairs and limits guide](https://github.com/bbqcoin-official/bbqcoin-swap-guides/blob/HEAD/bbqcoin-swap-pairs-limits.md) lists the amount range for each pair.

### How much does a swap cost?

Each swap carries a 0.5% service fee plus the network fee, and the quoted rate already includes the spread. The [fees guide](https://github.com/bbqcoin-official/bbqcoin-swap-guides/blob/HEAD/bbqcoin-swap-fees.md) shows where each line appears on the confirm screen.

### Should I pick a fixed or a floating rate?

Pick the fixed rate when you will send the deposit right away and want the payout amount to stay still for 15 minutes. Pick the floating rate for a smaller order where a minor move is acceptable, as the [rate guide](https://github.com/bbqcoin-official/bbqcoin-swap-guides/blob/HEAD/bbqcoin-swap-fixed-floating.md) explains.

### My swap failed. What happens to my coins?

The order becomes Failed or Refunded and the deposit returns to your refund address, minus the outgoing network fee. The [refund guide](https://github.com/bbqcoin-official/bbqcoin-swap-guides/blob/HEAD/bbqcoin-swap-failed-refund.md) explains the timing and the address rules.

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


## About and license

These guides are published by the bbqcoin-official account for users of the BBQCoin Wallet swap. The main app and its release files live in the [BBQCoin-wallet](https://github.com/bbqcoin-official/BBQCoin-wallet) repository. The guides are released under the MIT license stated in that repository README. For wallet setup and fixes, see [bbqcoin-wallet-guides](https://github.com/bbqcoin-official/bbqcoin-wallet-guides); for safety, see [bbqcoin-security-guides](https://github.com/bbqcoin-official/bbqcoin-security-guides).
