# MLBB Wiki Images

Hero portraits, base icons, skin splash art and circular skin avatar icons pulled from the
Mobile Legends: Bang Bang Fandom wiki (`mobile-legends.fandom.com`).

## Structure

```
wiki/
  <Hero>/
    portrait.<ext>        hero portrait (infobox)
    icon.<ext>            circular base hero icon
    skins/
      <Skin>.<ext>        full skin splash art
      <Skin> - avatar.<ext>  circular skin avatar icon
```

## Counts

- 135 heroes
- 1,133 skin splash images
- 995 skin avatar icons
- 135 hero portraits, 134 base icons
- 2,397 files, about 1.3 GB

## Source

Images are served from `static.wikia.nocookie.net` and downloaded at original size
(`?format=original`). Skin names were read from each hero page's gallery; role pages,
squad pages and sandbox pages were filtered out.

Artwork belongs to Moonton / Mobile Legends: Bang Bang. Wiki page text is CC BY-SA.
The scraper used to build this tree lives outside this folder at `tools/scrape_mlbb_wiki.mjs`.
