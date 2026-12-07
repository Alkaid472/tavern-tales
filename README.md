# 🍺 Tavern Tales

**A collaborative storytelling realm for Gno.land.** One storyteller opens a tale, and the rest of the tavern takes turns adding one line each. Nobody may write two lines in a row, so every tale is a real group effort. After 12 lines a tale is sealed as a finished story, and readers can cheer for the ones they love. Everything renders directly in gnoweb: no frontend, no backend, just a realm.

Built for the Gnome Tavern Hackathon (DoraHacks). Not affiliated with or endorsed by Gno.land.

## 🌐 Live on Gno.land testnet

Tavern Tales is deployed on the **Onyx testnet** (`onyx-1`, the current Gno.land testnet):

- **Realm (gnoweb):** https://onyx.testnets.gno.land/r/g160893qqzvq9x6xzcd0x73edhyrnkdfnpf7erfa/taverntales
- **First tale:** https://onyx.testnets.gno.land/r/g160893qqzvq9x6xzcd0x73edhyrnkdfnpf7erfa/taverntales:tale/1
- **Package path:** `gno.land/r/g160893qqzvq9x6xzcd0x73edhyrnkdfnpf7erfa/taverntales`
- **Deployer address:** `g160893qqzvq9x6xzcd0x73edhyrnkdfnpf7erfa`

Gno.land testnets only allow permissionless deploys under an address namespace, so the live realm uses `r/g160893qqzvq9x6xzcd0x73edhyrnkdfnpf7erfa/taverntales` instead of `r/alkaid472/taverntales` (the code is otherwise identical). Open a tale or add a line straight from gnoweb's action links, or with gnokey:

```bash
gnokey maketx call -pkgpath gno.land/r/g160893qqzvq9x6xzcd0x73edhyrnkdfnpf7erfa/taverntales \
  -func AddLine -args 1 -args "Your line here" \
  -gas-fee 1000000ugnot -gas-wanted 10000000 -max-deposit 10000000ugnot \
  -broadcast -chainid onyx-1 -remote https://rpc.onyx.testnets.gno.land:443 YOURKEY
```

## Demo

▶️ Demo video: [demo/tavern-tales-demo.mp4](demo/tavern-tales-demo.mp4) (63 s, captioned)

![Home](demo/home.png)
![Tale](demo/tale.png)

## Why

On-chain social apps are usually feeds of separate posts. Tavern Tales turns the chain into a shared writing table: every line is a transaction, every author is an address, and the finished story is a permanent piece of community fiction with full authorship history.

## Features

- **StartTale(title, opening)**: open a new tale; the opening is line 1.
- **AddLine(id, text)**: add the next line (1–280 chars). The same address can't write two lines in a row.
- **Cheer(id)**: one cheer per address per tale.
- **Auto-finish**: a tale is sealed at 12 lines and moves to *Finished tales*.
- **gnoweb pages**
  - `/r/alkaid472/taverntales` – the tavern: open tales, finished tales, top bards
  - `/r/alkaid472/taverntales:tale/{id}` – a tale line by line, with author and block height, plus one-click *Add the next line* / *Cheer* links (gnoweb `$help` action links)
  - `/r/alkaid472/taverntales:bard/{address}` – everything one storyteller has written
- **Safe rendering**: user text is escaped, so markdown/HTML injection renders as plain text; newlines are collapsed so one call is one line.
- **Events**: `TaleStarted`, `LineAdded`, `TaleFinished`, `Cheered` for indexers.
- Read-only helpers: `TaleCount()`, `LineCount(id)`, `CheerCount(id)`, `LinesBy(addr)`.

## Layout

```
r/taverntales/
  gnomod.toml            module gno.land/r/alkaid472/taverntales
  taverntales.gno        state + crossing functions
  render.gno             gnoweb Render() pages
  taverntales_test.gno   unit tests (flow, validation, finishing, cheers, rendering, escaping)
  demo_test.gno          a scripted evening at the tavern that prints the rendered pages
demo/                    demo video (tavern-tales-demo.mp4) + screenshots
```

## Run the tests

Requires the `gno` CLI (built from https://github.com/gnolang/gno).

```bash
cd r/taverntales
gno test -v .                 # all tests
gno test -v -run Demo .       # prints the rendered home, tale and bard pages
```

## Try it locally with gnodev

```bash
gnodev ./r/taverntales
# open http://127.0.0.1:8888/r/alkaid472/taverntales
```

## Use it on testnet

With gnokey (replace `KEY`, chain id and remote with the current testnet values from https://docs.gno.land/resources/gnoland-networks):

```bash
# start a tale
gnokey maketx call -pkgpath gno.land/r/alkaid472/taverntales -func StartTale \
  -args "The Gnome Who Sold Thunder" -args "Every full moon, a gnome rolled a barrel of thunder into the tavern." \
  -gas-fee 1000000ugnot -gas-wanted 5000000 -broadcast -chainid CHAIN_ID -remote RPC KEY

# add a line to tale 1
gnokey maketx call -pkgpath gno.land/r/alkaid472/taverntales -func AddLine \
  -args 1 -args "He sold it by the mug." -gas-fee 1000000ugnot -gas-wanted 5000000 \
  -broadcast -chainid CHAIN_ID -remote RPC KEY
```

Or just click the action links on the realm page in gnoweb and sign with Adena.

## Deployment

Testnet deployment link: _pending_ (see BUIDL page for the live link once deployed).

## License

MIT – see [LICENSE](LICENSE).
