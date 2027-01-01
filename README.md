# TCG Stats

**Live site: https://topdecktom.github.io/tcgstats/**

A stats viewer for **TCG Card Shop Simulator** (game version 1.0) saves. Drop in your save file to see:

- **Home** - cash, collection value, profit per day, lifetime net, plus a "needs a look" list (products to re-price, cards missing, opener value, tournament sign-ups)
- **Cards** - a visual binder for every set (Tetramon, Destiny, Ghost White/Black, Ascension) with every border and foil version, missing cards, your most valuable cards and price movers
- **Pricing** - every product's stock, your price vs market (and what "market rounded down" would be), margins and 30-day price trend
- **Openers & stock** - what your auto pack openers are holding and what it's worth, storage shelves, bulk boxes and decks
- **Graded** - your graded collection, grade spread and tournament prize pool
- **Records** - achievements, lifetime profit and loss, customer history and the daily reports
- **Compare** - two saves side by side: cards gained card by card and by set and rarity, packs opened, collection value, plus shop, money and day-by-day numbers. Drop or pick two saves at once
- **Pull rates** - border, foil, ghost and god pack odds from the game code, and your pulls compared with them
- **Grading Collector** - the cards you're closest on for the 10-grades achievement and the grades you're missing
- **Settings** - dark or light theme, red/green friendly or your own colors, and how foil cards look and move: Game foil (the game's own foil layers), a simple shimmer, or off
- **Tab links** - every tab is a link: Ctrl+click or middle-click one to open it in a new browser tab with your save already loaded
- **Markup calculator** - compare selling at market, +10%, +20% and +30% for any product: highest price for each sale chance step, profit per sale and per customer (Pricing tab, with a Per customer column in Product pricing)

## Your save never leaves your computer

Everything runs in your browser. The page reads the file you pick and does nothing else with it - there is no server and nothing is uploaded. The last save you opened is remembered in your browser only.

**Where saves live**

- Windows: `%USERPROFILE%\AppData\LocalLow\OPNeonGames\Card Shop Simulator`
- Steam Deck / Linux: `~/.steam/steam/steamapps/compatdata/3070070/pfx/drive_c/users/steamuser/AppData/LocalLow/OPNeonGames/Card Shop Simulator`

Pick `savedGames_Release0.json` (or 1, 2, 3 for other slots).

## Credits

- Unofficial fan tool, not affiliated with OPNeon Games. Card art, product art and game data © OPNeon Games, used with their permission.
- Built on the community save viewers by **Koala** (tcgcardshopsim.pythonanywhere.com) and **Magrave** (tcgsavereader.pythonanywhere.com). The customer wallet formula was decoded by Magrave.

## For maintainers

The site is static: `index.html` plus the `assets/` folder of images. No build step is needed to host it - GitHub Pages serves the files as they are.

- `index.html` holds the page, the script and the game reference data (monster names, item names, Ghost card order, achievement order), all taken from the game's own data files.
- Foil cards are drawn with WebGL using the values from the game's foil shaders and card prefab (the `FOIL` part of the script). Browsers without WebGL get the simple CSS foil.
- `assets/` holds the art as WebP: `m/` monster art, `g/` Ghost art, `a/` Ascension art, `f/` card frames and borders, `p/` product icons (by item number), `u/` interface icons. File names in `index.html` carry a `?v=` hash so browsers pick up changed images.
- Save fields the page reads: `m_CardCollectedList*`, `m_GenCardMarketPriceList*`, `m_ShelfSaveDataList`, `m_PackageBoxItemSaveDataList`, `m_AutoPackOpenerSaveDataList`, `m_GradedCardInventoryList`, `m_TournamentData`, `m_GameReportDataCollect*`, `m_IsAchievementUnlocked` and a few more - see `buildModel()` in `index.html`.

If a game update adds monsters, items or sets, the reference data in `index.html` (the `gamedata` block) needs the new entries.
