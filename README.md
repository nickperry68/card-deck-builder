# Card Deck Builder

A free playing-card deck builder that runs in your web browser. Pick a deck, a font and a back, and
download the 54 cards (52 plus two jokers) ready to print or to use in a game.

**Open it:** https://nickperry68.github.io/card-deck-builder/

Nothing is uploaded. If you give the page a folder of your own pictures, they stay on your computer.

## What it does

- Five decks built in: **Default** (traditional), **Porcelain**, **Neon**, **Steampunk** and **Antique**.
  Default loads with the page; the others load the first time you click them.
- **Font** for the corner letters and the JOKER word (seven to choose from).
- **Letters**: English (K Q J), French, German, Italian or Polish, where the corners are drawn in the font.
- **Back**: the deck's own back, or Navy roundel, Red trellis, Green suits or Charcoal outline suits.
- **Court cards**: pictures, or one big letter.
- **Card size**: poker (63 x 88 mm) or bridge (57 x 89 mm).
- **Your own deck**: drop a folder of pictures on the page (see below).

Downloads:

- the 54 cards at full size, as PNG pictures in a zip (a *deck pack*, below)
- small cards for a game, 500 px wide WebP pictures in a zip
- a print-at-home PDF (A4 or US Letter, nine cards a sheet, backs on the next sheet, crop marks)
- cards with bleed for a print shop, in a zip

## Using it offline

Download this repository (green **Code** button, then **Download ZIP**) and unzip it. Browsers don't let a page
opened by double-click fetch files, so either:

- open `index.html`, click **Choose a deck folder** and pick the `deck_builder_decks` folder: all five decks appear; or
- run a small local web server in the unzipped folder (for example `python -m http.server`) and open
  http://localhost:8000/, which then works exactly like the website.

## The built-in decks as ordinary pictures

Each built-in deck is a folder in `deck_builder_decks/` (`Default`, `Porcelain`, `Neon`, `Steampunk`, `Antique`),
laid out exactly like "your own deck" below, so you can copy one, change a picture and drop it back on the page.
They are the deck's *ingredients* (courts, ace, jokers, pips, corner letters, face, back), not the 54 finished cards;
for finished cards use a download.

- Full-card pictures are WebP, 1100 x 1500 px: courts, ace and jokers are lossless (exact see-through edges);
  `face` and `back` are textures at quality 94. Pips and letters are PNG.
- `deck.json` lists every file in the folder, so a program can fetch the lot without guessing names:

```json
{ "format": "deck-ingredients", "format_version": "0.1 (draft)", "name": "Neon",
  "files": ["AS.webp", "JC.webp", "...", "back.webp", "face.webp", "letters/A red.png", "...", "pips/Hearts.png", "picks.json"] }
```

## Making your own deck

Put your pictures in one folder, named like this, then drop the folder on the page. PNG, WebP or JPEG all work
(`KH.webp` is read as the king of hearts just like `KH.png`).
Only the four pips are needed; everything else is optional and the page fills in what is missing.

```
My Deck/
  pips/Hearts.png  pips/Clubs.png  pips/Diamonds.png  pips/Spades.png   (needed)
  JH.png QH.png KH.png  JC.png QC.png KC.png  JD.png QD.png KD.png  JS.png QS.png KS.png   (court pictures)
  AS.png                (a picture for any card, by the same names, replaces the drawn card)
  JOKER-R.png JOKER-B.png
  face.png              (the card's face texture, behind everything)
  back.png              (the card back)
  letters/              (picture corner letters, e.g. "K red.png", "K navy.png", "JOKER down red.png")
  picks.json            (optional settings, e.g. {"font": "MyFont.ttf"} to use your own font in the folder)
```

Pictures should be the card's shape (5 by 7, e.g. 1000 x 1400 px for a poker card) with see-through edges where the face should show.
You can also drop a folder holding several deck folders.

## The deck pack format (draft 0.1)

The full-size download is a zip with 54 pictures and a `manifest.json`:

```
AS.png 2S.png ... 10S.png JS.png QS.png KS.png   (then H, D, C the same way)
JOKER-R.png JOKER-B.png
back.png          (if the deck has a back)
manifest.json
```

Names are the rank then the suit letter (S H D C). `manifest.json` looks like this:

```json
{
 "format": "deck-pack",
 "format_version": "0.1 (draft)",
 "name": "Default",
 "cards": 54,
 "size": "poker",
 "trim_px": [1000, 1400],
 "corner_radius": 0.048,
 "image_type": "png",
 "files": { "AS": "AS.png", "2S": "2S.png", "...": "...", "JOKER-B": "JOKER-B.png" },
 "back": "back.png"
}
```

`files` maps every card to its picture, so a game never has to guess names. The small-cards zip is the same with
`"image_type": "webp"` (or `"jpg"`) and a smaller `trim_px`.

## Using a deck in your game

Unzip a deck pack into a folder next to your game (here `cards/`). This loads every card and draws one:

```html
<canvas id="table" width="800" height="400"></canvas>
<script>
async function loadDeck(folder) {
  const m = await (await fetch(folder + "/manifest.json")).json();
  const load = src => new Promise((ok, bad) => { const i = new Image(); i.onload = () => ok(i); i.onerror = bad; i.src = folder + "/" + src; });
  const cards = {};
  for (const [name, file] of Object.entries(m.files)) cards[name] = await load(file);
  const back = m.back ? await load(m.back) : null;
  return { manifest: m, cards, back };
}

loadDeck("cards").then(deck => {
  const ctx = document.getElementById("table").getContext("2d");
  const w = 150, h = w * deck.manifest.trim_px[1] / deck.manifest.trim_px[0];
  ctx.drawImage(deck.cards["AS"], 20, 20, w, h);       // the ace of spades
  ctx.drawImage(deck.back, 190, 20, w, h);              // a card face down
});
</script>
```

Run it from a local web server (for example `python -m http.server`), because browsers do not let a page
`fetch` files straight off the disk.

## Licences

- **Code**: MIT-0 (`LICENSE`). Use it for anything, no credit needed.
- **Card pictures**: CC0, public domain (`licences/PICTURES.md`). The cards you make are yours.
- **Fonts**: SIL Open Font License 1.1, one licence file per font in `licences/fonts/`.

Made by Nick Perry.
