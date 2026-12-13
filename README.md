# Saleh catalog

The built-in catalog of [Saleh](https://github.com/upiksaleh/saleh), a terminal
app for reading and listening to the Quran. It lists recitations from
[MP3Quran](https://mp3quran.net) and is rebuilt every day by GitHub Actions.

Saleh reads it from GitHub Pages, with jsDelivr and raw GitHub as mirrors:

- https://upiksaleh.github.io/saleh-catalog/catalog.json
- https://cdn.jsdelivr.net/gh/upiksaleh/saleh-catalog@main/catalog.json

`catalog.json` is signed with minisign. The public key is in
[`catalog.pub`](catalog.pub) and is also built into Saleh, which refuses a
catalog signed by any other key, an older `sequence`, or an expired root.

```sh
saleh catalog check . --key "$(cat catalog.pub)"
```

Audio and recitation data come from MP3Quran.
[Publisher's terms](https://apiquran.mp3quran.net/eng/privacy/)

## Publishing

The [Publish workflow](.github/workflows/publish.yml) installs `saleh` and
`catalog-gen` from the Saleh main branch, then runs `sh scripts/publish`. A new
version is signed and committed only when the content changes or the root is
within seven days of expiry. The minisign secret key is the repository secret
`SALEH_CATALOG_KEY`; its password, if any, is `SALEH_CATALOG_KEY_PASSWORD`.
