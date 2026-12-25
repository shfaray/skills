---
name: wallpapers
description: Find, vet, prepare and set desktop wallpapers (обои). Covers anime/art from the Wallhaven API, IRL photos via Yandex image search, 2K/4K sizing, 16:9 collages from portrait photos, and applying on KDE/GNOME/sway/Hyprland. Use when the user asks to find, download, change, install or set a wallpaper/обои, wants a wallpaper made from photos or art, or asks to search images for the desktop.
---

# Wallpapers

Find images, check them by eye, fit them to the screen, apply, confirm.

## 1. Survey the desktop

Completion: you know the DE, the apply command, and the real screen resolution.

```sh
echo "$XDG_CURRENT_DESKTOP $DESKTOP_SESSION $WAYLAND_DISPLAY"
xrandr | grep ' connected'          # or: wlr-randr; hyprctl monitors
which plasma-apply-wallpaperimage gsettings swaybg hyprpaper
```

Apply command by DE:

| DE | Command |
|---|---|
| KDE Plasma | `plasma-apply-wallpaperimage /abs/path.png` |
| GNOME | `gsettings set org.gnome.desktop.background picture-uri file:///abs/path` (also `picture-uri-dark`) |
| sway | `swaybg -i /abs/path` |
| Hyprland | `hyprctl hyprpaper wallpaper "eDP-1,/abs/path"` (needs hyprpaper running) |

The user asking for "2K" or "4K" is a size request, not the screen size. Note the gap if the panel is smaller: 2K/4K on a 1080p screen just downscales.

## 2. Find candidates

### Wallhaven API (art, anime, people-category cosplay)

No API key needed for search. Always `purity=100` (SFW).

```js
// Code Mode
const r = await fetch("https://wallhaven.cc/api/v1/search?q=femboy&atleast=2560x1440&ratios=16x9&purity=100&sorting=favorites&order=desc");
const j = await r.json();      // j.data[]: id, resolution, thumbs.small, favorites
```

Filters that work: `q`, `atleast=2560x1440`, `ratios=16x9`, `purity=100`, `sorting=favorites|toplist|relevance`, `page`. `categories=001` = people only (real photos), `111` = all.
Full image: `GET https://wallhaven.cc/api/v1/w/<id>` → `data.path` is the direct URL.

### IRL photos (Yandex → Pinterest)

Reddit, Bing Images, DuckDuckGo's image API and DeviantArt's search all refuse scripts (403/429/captcha). Yandex works and returns Pinterest originals.

```js
const UA = {"User-Agent":"Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/122.0 Safari/537.36","Accept-Language":"ru-RU,ru;q=0.9"};
const r = await fetch("https://yandex.ru/images/search?text=" + encodeURIComponent(q), {headers: UA});
const t = await r.text();
const urls = [...t.matchAll(/&quot;origUrl&quot;:&quot;(.*?)&quot;/g)].map(m => m[1]);
```

30 results per query; dedupe on the URL without `?query`. Run 4–5 phrasings in both languages (`catboy cosplay`, `кошкомальчик косплей`, `neko boy cosplay photo`) — the sets differ a lot. `i.pinimg.com` URLs download fine with `curl -sL -A "Mozilla/5.0"`.

## 3. Vet every image

Completion: every image you keep has been looked at and passed.

Download the small thumbs first (Wallhaven `thumbs.small`, or the 474x/736x Pinterest URL), then `read` them. Build the shortlist only from what you actually saw. Cut:

- anything sexually explicit — keep it SFW;
- chains, cuffs or similar restraint props;
- stock photos or anyone who looks like a minor;
- low-res duplicates of a better shot.

## 4. Save and fit 16:9

Save with descriptive names to `~/Pictures/Wallpapers/`, IRL sets in `~/Pictures/Wallpapers/<theme>/`.

Portrait photos are the norm for cosplay/selfie sources and look wrong stretched across 16:9. Build a collage instead — three panels, cover-cropped from the top so heads stay:

```sh
magick a.jpg -resize 853x1440^ -gravity north -extent 853x1440 /tmp/p1.png
magick b.jpg -resize 853x1440^ -gravity north -extent 853x1440 /tmp/p2.png
magick c.jpg -resize 853x1440^ -gravity north -extent 853x1440 /tmp/p3.png
magick /tmp/p1.png /tmp/p2.png /tmp/p3.png +append \
  -gravity center -background black -extent 2560x1440 ~/Pictures/Wallpapers/collage_2k.png
```

`853 × 3 = 2559`, so the final `-extent` is what lands on exactly 2560×1440. `-gravity center` alone cuts foreheads on narrow images; `north` keeps the face.

## 5. Apply and confirm

Completion: the apply command exits 0 and its success message is in the output; the file it names exists.

```sh
plasma-apply-wallpaperimage ~/Pictures/Wallpapers/collage_2k.png
```

KDE answers "… успешно использовано в качестве обоев всех рабочих столов". Always tell the user the previous file name so they can revert with one command.

## Gotchas

- Check `identify` on anything you build — a collage or resize that silently fails to the wrong size still "applies" fine.
- Wallhaven search results omit `tags`; fetch `/api/v1/w/<id>` if you need them.
- Pinterest `originals/` can still be under 1000 px on the short side. Say so rather than letting the user discover a blurry 4K desktop.
- Reusing a filename overwrites it; `plasma-apply-wallpaperimage` reads the path at call time, so rebuild-then-apply is safe.
