# Recovery Phrase Fixer — v1.1
Find typos and out of order words in BIP39 Recovery Phrases

Recovery Phrase Fixer is a single-file, offline web app that helps you troubleshoot a BIP39 recovery phrase by checking word validity and verifying the BIP39 checksum. [web:47]

## What it does

- **Verify Recovery Phrase**: Checks whether the phrase is BIP39 checksum-valid. [web:47]
- **Find Possible Spelling Errors**: Highlights any entered words **not** in the embedded BIP39 English wordlist and tests likely in-place spelling corrections (it does **not** change word order). [web:32]
- **Find Possible Swapped Words**: Tests likely word-order mistakes (it does **not** change spelling) and reports candidates that pass the BIP39 checksum. [web:47]
- **Stop**: Cancels an active search (enabled only while searching).

> “VALID” means checksum-valid only; it does not guarantee the phrase matches your wallet (passphrase, derivation path, wallet implementation, and account selection can still differ). [web:47]

## Security warning (run offline)

**Never** enter a real recovery phrase into a website or any online tool.  
Download this repository and run the HTML file **locally**—ideally on an offline/airgapped computer—because exposing a seed phrase can permanently compromise funds.

Recommended workflow:
1. Download/clone the repo.
2. Disconnect from the internet (airplane mode / unplug network).
3. Open the HTML file directly in a browser (double-click it).
4. Use the tool, then close the tab/browser when finished.

## How to use

1. Open the included HTML file in a modern browser (Chrome/Firefox/Safari/Edge).
2. Paste or type your 12/15/18/21/24-word phrase (spaces or commas).
3. Choose the appropriate action:
   - Use **Find Possible Spelling Errors** if you suspect a misspelled word.
   - Use **Find Possible Swapped Words** if you suspect the words are out of order.
   - Use **Verify Recovery Phrase** to check the phrase as-is.
4. Review results:
   - Unknown words are shown prominently first.
   - Checksum-valid candidates appear in the Results list. [web:47]

## Implementation notes

- The BIP39 English wordlist is embedded directly in the HTML file (no downloads required at runtime). [web:32]
- The checksum verification follows the BIP39 specification (SHA-256 entropy checksum). [web:47]
- Search is intentionally capped (max candidates / max results) to avoid combinatorial explosion.

## Limitations

- This tool only checks BIP39 word validity and checksum validity; it does not derive addresses, query blockchains, or confirm wallet/account matches. [web:47]
- If your wallet uses a BIP39 passphrase (“25th word”), a checksum-valid mnemonic can still restore a different wallet.

## Attribution

- BIP39 English wordlist source: Bitcoin BIPs `bip-0039/english.txt`. [web:32]
- BIP39 specification and checksum rules: `bip-0039.mediawiki`. [web:47]
