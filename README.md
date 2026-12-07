# flop-chat — Technocore DID (.pem) → Talisman wallet JSON

> **Author / ساخته‌شده توسط:** [Soli — @solixbt on X](https://x.com/solixbt)
>
> **Other languages / زبان‌های دیگر:** [فارسی](README.fa.md) · [日本語](README.ja.md) · [中文](README.zh.md)

## What this is for

Some users of the Technocore chat bot were active with a FLOP agent **DID**
and an `identity.pem` file. To keep using **that same identity** on the FLOP
testnet — for example with the faucet and FLOP Chat — they need the same
account inside a wallet such as **Talisman**.

This tool does exactly that one conversion, nothing else:

```
identity.pem  +  your .pem password
        ↓  (in your browser only)
Polkadot.js wallet JSON file
        ↓  (Import via JSON in Talisman)
the same account, as a Talisman wallet
```

It was made by **solixbt** to make that step simpler for those users.

## How to use it

The whole tool is one file, `index.html`, and it runs on your own computer:

1. **Download the file** — open this direct link and save it:
   https://raw.githubusercontent.com/0xsoli/flop-chat/main/index.html
   
   (Right-click the link → "Save link as…" → save it as `index.html`.
   Or open the repository page, click `index.html`, then click **Raw**,
   then save the page with Ctrl+S / Cmd+S.)
2. **Check it:** the file should be about 77 KB, and you can open it in
   any text editor and read it before using it.
3. **Double-click `index.html`.** It opens in your browser (Chrome,
   Firefox or Edge). No account, no sign-up, no upload.
4. **You do not even need the internet** after downloading — the file
   works offline. If you want extra peace of mind, disconnect from Wi-Fi
   before you open it and do the conversion.
5. Now follow the steps below, starting at step 2.

## How it works, step by step

1. **Open the downloaded `index.html` file.**
2. **Upload your `identity.pem` file**, or paste its text into the page.
   This is the file the Technocore bot gave you when your DID was created.
3. **Type your `.pem` password** — the password you chose when the DID was
   created. It is used only to decrypt the file, in your browser.
4. **Check the result.** The page shows you:
   - your DID, e.g. `did:key:z6Mk…`
   - your wallet address in generic format, e.g. `5Ddk…`
   - the same address in Polkadot format, e.g. `12a3…`
   
   **Stop and do not continue if these do not match your own DID/address.**
   A wrong password, or a different `.pem` file, gives a different address.
5. **Choose a password for the JSON file.** This is a *new* password, only
   for the wallet backup file. Remember it — Talisman will ask for it.
6. **Download the JSON file.** That is a standard Polkadot.js wallet backup
   (version 3, ed25519, scrypt + xsalsa20-poly1305).
7. **Import it into Talisman:** Add Account → Import → **Import via JSON**
   → select the downloaded file → enter the JSON password you chose in
   step 5. Talisman should now show the same `5Ddk…` account.
8. **Use that account** (not any other Talisman account) on:
   - Faucet: https://faucet.flop.network/
   - FLOP Chat: https://chat.flop.network/

## Your files are never stored or sent anywhere

**Please read this before you use the tool — this is the whole point of
publishing the code:**

- **There is no server, no database, no account and no analytics.**
  The tool is a single static file, `index.html`.
- **Your `.pem` file, your passwords and your seed never leave your
  browser.** They are not uploaded, not sent to any server, and not saved
  anywhere. Closing the tab discards them.
- **Nothing is stored.** If you reload the page, you have to start again.
- The crypto libraries the page needs (tweetnacl 1.0.3 and scrypt-js
  3.0.1) are **bundled inside `index.html` itself** — the page does not
  load its crypto code from a CDN, so it works even when a CDN is
  unreachable. The only optional outside request is the Google Fonts
  stylesheet for the Vazirmatn font; it carries none of your data, and the
  page works without it.
- **You can read the whole code before using it.** The entire tool is
  `index.html` in this repository — one file, about 77 KB. Search it for
  `fetch(`, `XMLHttpRequest` or any upload: there is no code that sends
  your data anywhere. If you do not trust it, do not use it — use the
  manual Polkadot.js Apps route instead (paste `0x` + your seed as a
  "Raw seed" with Edwards/ed25519, then export a JSON backup from there).

## Safety rules — do not skip these

- **Never send your `.pem` file, its password, your seed or your JSON
  password to anyone** — not in a chat, not to support, not to the author
  of this repository. Nobody needs them to help you, and this tool never
  asks for them anywhere except inside your own browser.
- **Keep a backup** of your `identity.pem` and of the downloaded JSON file
  somewhere safe and offline. If you lose both, the account cannot be
  recovered.
- **Check the DID and address** shown in step 4 against your own records
  before importing anything.
- Only `identity.pem` files in the standard **PKCS#8** format
  (`-----BEGIN ENCRYPTED PRIVATE KEY-----`) are supported. OpenSSH-format
  key files are not supported.
- A wrong `.pem` password gives an error — that is expected, and it means
  nothing was decrypted.

## Files in this repository

| File | What it is |
| ---- | ---------- |
| `index.html` | The whole tool. One file, runs entirely in the browser. |
| `README.md` | This file (English). |
| `README.fa.md` | The same guide in Persian / فارسی. |
| `README.ja.md` | The same guide in Japanese / 日本語. |
| `README.zh.md` | The same guide in Chinese / 中文. |

## Disclaimer — please read

- **This repository was made by [solixbt](https://x.com/solixbt) to make
  the above step simpler for users. It has no affiliation with, and is not
  endorsed, sponsored or supported by, FLOP Labs or the FLOP team.**
- **This project is provided for research and educational purposes only.**
  It is not an official FLOP tool, not a wallet, and not financial advice.
- **Use it at your own risk.** The software is provided "as is", without
  any warranty of any kind. The author is not responsible for any loss of
  funds, tokens, keys, accounts or rewards, or for any damage arising from
  using this tool or the instructions in this repository.
- Nothing here guarantees any reward, voucher, airdrop or allocation from
  FLOP or anyone else. Testnet rules, fees and rewards can change at any
  time — always check the official FLOP sources yourself, and do your own
  research (DYOR) before spending anything.
- If anything in this repository conflicts with the official FLOP
  documentation, the official documentation wins.
