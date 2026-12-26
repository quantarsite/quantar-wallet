# Quantar Testnet Wallet

Command line wallet for the Quantar testnet. Every transaction needs two post-quantum signatures: ML-DSA-87 and SLH-DSA.

Test network only. Test coins have no monetary value.

## How to use

1. Download the file for your system from [Releases](https://github.com/quantarsite/quantar-wallet/releases/latest) and unzip it.
2. Open a terminal in the unzipped folder (PowerShell on Windows). Double-clicking the program will not work.
3. Create a wallet.
   - Windows: `.\qtrc-wallet.exe new`
   - Mac and Linux: `./qtrc-wallet new`
4. Run the same command with `faucet` instead of `new` to get test coins, then `balance` to check them.

If macOS blocks it, run `xattr -d com.apple.quarantine qtrc-wallet` once.

Keep a copy of your key file. Whoever has it controls the wallet.

You can check your download against the `SHA256SUMS` file in the release.

Questions: contact@quantarnetwork.com
