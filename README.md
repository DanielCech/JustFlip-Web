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

## Localized product trailer

The trailer exists per locale: English keeps `images/justflip-trailer.mp4` and `justflip-trailer-poster.jpg`, every other locale has `images/justflip-trailer-<locale>.mp4` and `justflip-trailer-poster-<locale>.jpg`. `js/i18n.js` swaps the source, poster and download link (`data-trailer-locale`). Each file is the locale's `social-baked-nowash` render from the app repo (`ios/Video`, see its README → "Localised two-phone master"), with the music track copied from the English trailer:

```sh
R="<Screenshots>/Promo/iOS/de/dark/social-baked-nowash/social-baked-nowash.mp4"
ffmpeg -i "$R" -i images/justflip-trailer.mp4 -map 0:v:0 -map 1:a:0 -c copy -movflags +faststart images/justflip-trailer-de.mp4
ffmpeg -ss 1.0 -i images/justflip-trailer-de.mp4 -frames:v 1 -q:v 3 images/justflip-trailer-poster-de.jpg
```
