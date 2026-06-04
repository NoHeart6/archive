# archive

Full archive of my GitHub projects, frozen on 2026-06-04.

## What's here

- `manifest.json` — metadata for every repo (43 entries)
- `bundles/` — source-only tarball, split into parts because GitHub caps single assets at 100MB

## Download

Grab the release: [**v1.0 archive-2026-06-04**](../../releases/tag/v1.0)

Or clone and reassemble:

```bash
git clone https://github.com/NoHeart6/archive
cd archive/bundles
cat noheart6-archive-2026-06-04.tar.gz.part* | tar xzf -
```

## Repos included

43 repos. Full list in `manifest.json`. A few highlights:

| repo | what it is |
|---|---|
| `urban-couscous` | misc |
| `panel_bedrock_cmd` | panel for bedrock stuff |
| `vps` | nginx + SOCKS5 + mailpit notes |
| `linux` | linux config dump |
| `money` | small JS money thing |
| `toko-monel` | PHP storefront |
| `furnitur-jepara` | PHP product catalogue |
| `NoHeart6` | this profile's config |

## Caveats

- `.git/`, `node_modules/`, `vendor/`, `dist/`, `build/` stripped — source only
- Binary assets >50MB skipped (a few PSD/AI/video files dropped)
- `cursor-wisnu` not included (private, auth failed at clone time)
- 2 repos with no extractable source after exclusions: `uas-aljabar`, `sturdy-waddle`
