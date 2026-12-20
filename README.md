# JustFlip-Web
A web page for the JustFlip app

## Localized images

Every app screenshot on the page exists once per locale as `images/<name>-<locale>.png` and is swapped by `js/i18n.js` (`data-image-base`). The hero, devices, Markdown and Apple Watch poster images are generated from the app's screenshot captures, in the app repository:

```sh
cd ios/Tools/StoreAssets
./store-assets render web                     # all 9 locales, writes into this repo's images/
./store-assets render web --locales de --only hero
```

See `ios/Tools/StoreAssets/README.md` → "Website images" for which capture goes where.
