# promptShield: offline document anonymizer for AI

promptShield replaces the names, ID numbers and other personal data in your documents with codes, on your own computer. Give the coded document to ChatGPT, Claude or any other AI, then bring its answer back and promptShield puts the real values in.

- **Website:** https://promptshield.ca
- **Download for Windows:** https://promptshield.ca/download
- **Free version in your browser:** https://app.promptshield.ca
- **Support:** support@promptshield.ca

## What it does

1. **Detect.** Open a PDF, Word, Excel, PowerPoint or image file. promptShield marks the personal data, and reads scanned pages with OCR.
2. **Review.** You see every mark and change what you want before anything is written.
3. **Encode or redact.** Encode swaps each value for a code you can reverse. Redact removes it for good.
4. **Decode.** Bring back the AI's answer and the codes become the real names and numbers again.

Documents are processed 100% offline.

## Languages

English, French, German, Spanish, Italian, Dutch, Portuguese, Polish and Japanese, with the ID numbers of 18 countries.

## Price

| Plan | Price (USD, before tax) |
| --- | --- |
| Web Starter, in the browser | Free |
| Desktop trial | 7 days free, no account or card |
| Desktop Week Pass | $9, one payment |
| Desktop Basic | $29 a month, or $24 a month billed yearly |
| Desktop Pro | $59 a month, or $47 a month billed yearly |

## How well it detects

Measured against Microsoft Presidio on 48 labelled documents in 8 languages. The documents, the labels, both tools' output and the scorer are public: [pii-detection-benchmarks](https://github.com/promptshield-Inc/pii-detection-benchmarks).

## About this repository

It holds signed Windows installers, not source code: promptShield is closed source. The current version is always at https://promptshield.ca/download.

Every installer is signed by **promptshield inc**. To check one:

```powershell
Get-AuthenticodeSignature .\promptShield_*_x64-setup.exe | Format-List Status, SignerCertificate
```

It installs for the current user and needs no administrator rights. For unattended installs:

```powershell
.\promptShield_1.5.2_x64-setup.exe --silent
```

Exit codes: `0` success, `3010` success but a restart is required, `1` failure.
