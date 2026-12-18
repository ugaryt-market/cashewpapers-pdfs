# cashewpapers-pdfs

PDF storage for [Cashew Papers](https://github.com/ugaryt-market/cashewpapers).

This repository only holds files. The website, generator and metadata live in
the main `cashewpapers` repository, which lists every file stored here in its
`pdf-manifest.json`.

Paths here are identical to the main repository:

```text
papers/<subject>/.../<file>.pdf
→ https://raw.githubusercontent.com/ugaryt-market/cashewpapers-pdfs/main/papers/<subject>/.../<file>.pdf
```

Do not rename or move files here without regenerating the manifest in the main
repository (`node scripts/migrate-pdfs.js --target ../cashewpapers-pdfs`).
