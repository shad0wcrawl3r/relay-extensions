# relay-extensions

The index of plugins Relay can install (Settings → Plugins → Available).
Relay's design: `design/plugins.md` §6 in the Relay repo.

## Adding a plugin

Open a pull request that adds one file: `plugins/<plugin id>/<version>.json`.

```json
{
  "manifest": { "id": "acme.notes", "name": "Notes", "publisher": "Acme", "version": "1.2.0",
                "min_relay": "0.1.4", "exec": "acme-notes", "services": ["Notes"], "permissions": ["vault"] },
  "downloads": {
    "darwin/arm64": { "url": "https://github.com/acme/notes/releases/download/v1.2.0/acme-notes-darwin-arm64", "sha256": "<64 hex>" },
    "linux/amd64":  { "url": "https://…", "sha256": "…" }
  },
  "source": "https://github.com/acme/notes"
}
```

- `manifest` is the plugin's manifest, as Relay reads it.
- Each download is the plugin's executable for that platform (`darwin/arm64`, `darwin/amd64`,
  `linux/amd64`, `linux/arm64`, `windows/amd64`), over https, with its sha256.
- `source` is where its code is. A plugin without published source says `"closed_source": true`
  instead, and Relay labels it so.

The checks on every pull request:

- the entry is valid as Relay will check it before installing (ids, permissions, https, hashes);
- every download matches its sha256;
- the plugin answers Relay's handshake on macOS and Linux;
- no version already published changed or disappeared. A published version is fixed by its hash:
  to change anything, add a new version.

After merging, CI builds `index.json` with a sequence number one higher than the last, signs it
with Relay's index key (minisign 2, SLH-DSA: a post-quantum signature) as `index.json.minisig`
and pushes both to this repo's `index` branch. Relay's site checks the signature again and serves
them at `https://relay.shadowcrawler.dev/extensions/`. Relay checks the
signature, refuses an index older than one it has seen, and checks each download's hash
before installing and the installed file's before each launch.

## Checking the index yourself

With minisign 2:

```sh
curl -fsSLO https://relay.shadowcrawler.dev/extensions/index.json
curl -fsSLO https://relay.shadowcrawler.dev/extensions/index.json.minisig
minisign -V -m index.json -x index.json.minisig -p relay-index.pub
```

`relay-index.pub` here is the public key; the same key is built into Relay.

## Maintainers

- Secrets: `INDEX_SECRET_KEY`, the minisign secret key file's contents. The key has no password,
  so `INDEX_KEY_PASSWORD` stays unset. The public key is built into Relay
  (`native/src/plugin_store.rs`, `INDEX_KEY`).
- `RELAY_SITE_TOKEN` (optional): a fine-grained token for the Relay repo with Actions: read and
  write, so publishing redeploys the site at once. Without it the site takes the new index at its
  next deploy.
- `RELAY_REF` in the workflows is the Relay branch the checks are built from.

## Running the checks locally

From a Relay checkout (`plugins/native` until it merges):

```sh
cargo build --release --manifest-path native/Cargo.toml -p relay-plugin --bin relay-index
native/target/release/relay-index check <this repo>/plugins
native/target/release/relay-index handshake ./your-plugin <this repo>/plugins/<id>/<version>.json
```
