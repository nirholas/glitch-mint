# Glitch Mint

Glitch Mint (the `glitch-mint` repository) is a static browser tool that stores the phrase you type in a SHA-256 hashed JSON record as the `content` field, and measures that record against the 4,096-byte Solana transaction v1 limit (legacy transactions cap at 1,232 bytes).

Open it at https://nirholas.github.io/glitch-mint/. Everything runs in your browser: no server, no account, no analytics, no key custody.

Despite the name, it does not generate glitch art and does not mint anything. There is no SVG code, no seed input, no randomness and no mint logic in the repository: the `render` field is the fixed label `svg-or-data-uri` and no image is drawn. The only part that is repeatable is `contentHash`, the SHA-256 of your text.

## What it does

1. You edit a text box. Any text. The default is a one-line sentence that starts "A tiny monochrome artifact about being early" and ends "signed, weird, and permanent."
2. **Generate payload** returns a JSON envelope with `protocol: "txv1-labs/1"`, `product`, `type` (`art`), a `createdAt` timestamp, `contentHash` (SHA-256 of your trimmed input text, via Web Crypto), and `render: "svg-or-data-uri"`, a fixed label (nothing is rendered or previewed), and `content`, your trimmed text included whole.
3. The meter shows the JSON's UTF-8 size, how many v1 transactions it would need (size plus a fixed 320-byte overhead allowance, in 4,096-byte units), and how many fewer that is than legacy (size plus 220 bytes, in 1,232-byte units). These are fixed heuristics, not a serialized transaction.
4. **Copy** puts the JSON on the clipboard. **Download** saves it as `glitch-mint-payload.json`.
5. **Connect wallet** finds a Wallet Standard wallet, connects it, and labels the button with a shortened address and `v1` or `no v1`, from the `supportedTransactionVersions` of that wallet's `solana:signAndSendTransaction` feature. It never asks for a signature. With no wallet installed it prints "No Wallet Standard wallet detected" under the output.

It does not generate or render glitch art or SVG, take a mint seed, mint an NFT, sign, or send a transaction. The output is an artifact for you or another program to use.

## Run locally

Needs Node (CI runs 22) for the test and build, and Python 3 for the dev server.

```bash
git clone https://github.com/nirholas/glitch-mint
cd glitch-mint
npm test          # checks concept.json and app.js
npm run build     # copies index.html, app.js, styles.css, _headers into dist/
npm run dev       # python3 -m http.server 4173, then open http://localhost:4173
```

`npm run deploy` builds and runs `wrangler deploy` (Cloudflare Workers static assets, config in `wrangler.jsonc`); it needs an authenticated Wrangler and `npm install` for the dev dependency. The public copy above is served by GitHub Pages straight from the repository root.

## FAQ

### What is Glitch Mint?

A single-page tool (`index.html`, `app.js`, `styles.css`, no dependencies) that stores your text in a hashed JSON object and shows how that object sizes against Solana transaction v1.

### Does it generate glitch-art SVGs?

No. There is no drawing or filter code. Your text is copied into the JSON `content` string, and `render` is a fixed label that says an SVG or data URI is expected by whatever consumes the file. If you paste SVG markup, it is stored as text, not displayed.

### Is there a mint seed?

No. The page has one text box and no seed field. The only value derived from your text is `contentHash`, which is the SHA-256 of the trimmed input, so the same phrase always gives the same hash. Nothing else about the output is seeded.

### Does it mint an NFT?

No. It has no network code, no token program call and no signing. Its output is a JSON text you copy or download, and any minting would be a separate step done elsewhere.

### Is the output deterministic?

The `contentHash` is: it is the SHA-256 of your trimmed input text, so the same text always gives the same hash. The JSON as a whole is not, because it includes a `createdAt` timestamp.

### What input format does it accept?

Free text. The whole trimmed text is stored as `content`; nothing is parsed.

### How accurate is the size estimate?

It is a rule of thumb. The tool measures the JSON text and adds a fixed 320 bytes (v1) or 220 bytes (legacy) for signatures and overhead. Wallets can change a transaction after you build it, so treat the result as a rough check, not a guarantee.

### Does it sign or send anything?

No. Connect wallet only connects through Wallet Standard and reads which transaction versions the wallet supports. There is no signing or sending code in the repository.

### What is Solana transaction v1?

A transaction format specified in [SIMD-0385](https://github.com/solana-foundation/solana-improvement-documents/blob/main/proposals/0385-transaction-v1.md): version byte 129 (`0x81`), up to 4,096 bytes (legacy: 1,232), up to 64 accounts, and no address lookup tables. This page's "0x81 discriminator" figure is that version byte.

### Can I use it in production?

Not as a sender. It is an unaudited prototype that stops at payload generation. See [docs/PRODUCT.md](docs/PRODUCT.md).

## License

MIT. See [LICENSE](LICENSE).

## Star History

[![Star History Chart](https://api.star-history.com/svg?repos=nirholas/glitch-mint&type=Date)](https://www.star-history.com/#nirholas/glitch-mint&Date)

<!-- three.ws:growth -->
## Support the project

If glitch-mint saves you time, **[star it on GitHub](https://github.com/nirholas/glitch-mint)**. Stars are how other developers and AI agents find the repositories worth trusting, and they cost you one click.

Know someone who would use it? [Post on X](https://twitter.com/intent/tweet?text=glitch-mint%3A%20Hash%20a%20phrase%20into%20a%20JSON%20record%20with%20a%20Solana%20v1%20byte%20meter&url=https%3A%2F%2Fgithub.com%2Fnirholas%2Fglitch-mint) · [Share on Bluesky](https://bsky.app/intent/compose?text=glitch-mint%3A%20Hash%20a%20phrase%20into%20a%20JSON%20record%20with%20a%20Solana%20v1%20byte%20meter%20https%3A%2F%2Fgithub.com%2Fnirholas%2Fglitch-mint) · [Share on LinkedIn](https://www.linkedin.com/sharing/share-offsite/?url=https%3A%2F%2Fgithub.com%2Fnirholas%2Fglitch-mint) · [Submit to Hacker News](https://news.ycombinator.com/submitlink?u=https%3A%2F%2Fgithub.com%2Fnirholas%2Fglitch-mint&t=glitch-mint%3A%20Hash%20a%20phrase%20into%20a%20JSON%20record%20with%20a%20Solana%20v1%20byte%20meter) · [Share on Reddit](https://www.reddit.com/submit?url=https%3A%2F%2Fgithub.com%2Fnirholas%2Fglitch-mint&title=glitch-mint%3A%20Hash%20a%20phrase%20into%20a%20JSON%20record%20with%20a%20Solana%20v1%20byte%20meter)

## Built for AI agents too

Coding agents and LLM tooling can read this repo directly: [AGENTS.md](./AGENTS.md), [llms.txt](./llms.txt), [llms-full.txt](./llms-full.txt). Point an agent at `https://github.com/nirholas/glitch-mint` and it has the context it needs.

## More from the same author

- [All repositories by nirholas](https://github.com/nirholas/nirholas#readme): the full catalog, grouped by topic
- [three.ws](https://three.ws): the platform for 3D AI agents with Solana wallets, a skill marketplace and x402 payments
- Questions or ideas: [open an issue](https://github.com/nirholas/glitch-mint/issues) or [start a discussion](https://github.com/nirholas/glitch-mint/discussions)

## Contributors

[![Contributors](https://contrib.rocks/image?repo=nirholas/glitch-mint)](https://github.com/nirholas/glitch-mint/graphs/contributors)

<!-- /three.ws:growth -->
