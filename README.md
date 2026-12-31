# IQ

Daily puzzles, maths training and quick brain games, free and offline, on your iPhone and PC.

- **Today’s puzzles** (a new one each day, the same all day, with streaks and unlimited practice): Word, Bee, Equation, Chess, Globe, Sudoku, Code (crack the colour code) and Nonogram (picture logic).
- **Maths** (from Speed Maths, with the same settings and scores): Mental maths, Advanced maths, Probability, and Estimathon (estimate with a range, scored for tightness, no clock).
  - Probability practice has 123 question types across 10 topics (dice and coins, cards, drawing from a bag, counting,
    expected value, conditional probability, random points, Markov chains, distributions, and classic interview puzzles).
    It tests intuition: each answer has a clean route (symmetry, complements, linearity, stars and bars, conditioning)
    and needs only realistic trader arithmetic: a factorial, a choose number, a product of simple fractions, or at most
    2-digit × 2-digit. Never long sums of choose numbers or brute-force counting.
    Every question type is equally likely, with fresh random numbers and wording each time; an identical question
    you have already had (among your last 4,000) is avoided by drawing new numbers for the same type.
    Every answer is exact, and was checked by brute force or simulation.
- **Trading**: **Trading floor** (a simulated exchange with four shares and an ETF, live order books, computer market makers and traders, news, volatility pauses, fees and rebates, and an end-of-day report), Scalper (60-second trading), Market Making (make a market around a fair value) and Kelly (how much to bet on a 60% coin).
- **Training** (best scores kept): Memory grid, Sequences, Triples, Colour clash, N-back, Minesweeper (right-click flags on a computer), 2048, the **Chess studio** (play nine bots from beginner to full-strength Stockfish, with hints, undo and a move-by-move review; works offline), and the **Puzzle shelf**: 16 logic puzzles from Simon Tatham’s collection (Bridges, Light Up, Tents, Loopy, Galaxies, Net, Unruly, Towers, Keen, Signpost, Range, Untangle, Pearl, Magnets, Dominosa and Singles), each in its own `puzzle-….html` file.

## Put it online

1. On GitHub, open your public repository `iq` (or create it).
2. **Add file → Upload files**, select every file from this folder (there are no sub-folders), and drop them in. Files with the same names are replaced. Commit.
3. **Settings → Pages → Deploy from a branch → main, / (root) → Save.**
4. It’s at `https://ri-cai.github.io/iq/`. On your iPhone, open it in Safari, tap Share, then **Add to Home Screen**.

Progress is saved on each device. Nothing is uploaded anywhere.

## Your Speed Maths scores

- **On a computer**, IQ finds your Speed Maths scores and settings by itself, because both apps live on `ri-cai.github.io`.
- **On an iPhone**, each home-screen app keeps its own data, so move them once: in the Speed Maths app, tap **Copy scores for IQ** at the bottom of the page. Then in IQ, open any Maths game, tap **Bring your scores from Speed Maths**, paste, and tap **Bring them in**. (The link only appears while IQ has no maths scores yet.)

After that you can delete the Speed Maths app and its repository if you like.

## Credits

- Chess pieces: the classic set by Cburnett and Rfc1394 (Wikimedia Commons), CC BY-SA 3.0, from cm-chessboard by shaack.

- Chess puzzles: the [Lichess puzzle database](https://database.lichess.org/#puzzles) (CC0, public domain), via a selection published by FeXd/puzzle-chess.
- Map, city locations, and the population and GDP figures in Estimathon (World Bank data): [Natural Earth](https://www.naturalearthdata.com/) (public domain).
- Words: the ENABLE word list (public domain); common words chosen with the English Speller Database / SCOWL (MIT-like licence) and [wordfreq](https://github.com/rspeer/wordfreq) (data CC BY-SA 4.0). Countdown, Word grid and Word ladder use `words.json`: ENABLE, with everyday words picked by wordfreq frequency.
- [chess.js](https://github.com/jhlywa/chess.js) 0.13.4 (BSD 2-Clause, see `LICENSE-chess.js.txt`).
- Chess pieces: Noto Sans Symbols 2 (SIL Open Font License, see `OFL.txt`).
- Chess studio engine: [Stockfish](https://github.com/official-stockfish/Stockfish) 19, lite single-threaded build by [Nathan Rugg’s stockfish.js](https://github.com/nmrugg/stockfish.js) (`stockfish-19-lite-single.js` and `.wasm`), GPL-3.0 (see `LICENSE-stockfish.txt`). Its source code is at those links.
- Puzzle shelf: [Simon Tatham’s Portable Puzzle Collection](https://www.chiark.greenend.org.uk/~sgtatham/puzzles/), in Mike Edmunds’ HTML5 version, with jQuery; all MIT licence (see `LICENSE-puzzles.txt`).

### How the chess bots' ratings were set
Dot (1350) up to Hex (2600) use Stockfish's own calibrated strength setting. Stockfish can't play below 1320,
so Pip (400), Bea (700) and Cal (1000) pick among the engine's top moves with human-like randomness and the odd careless move.
Their settings were tuned by playing thousands of games with this app's own engine:
- Cal against Dot: 14.9% over 151 games, so about 1050 (likely between 950 and 1120).
- Bea against Cal: 14.0% over 884 games, about 315 below Cal, so about 730.
- Pip against Bea: 13.9% over 782 games, about 315 below Bea, so about 415.
Gus and Hex were also checked: their moves were no worse at the app's short thinking time than at five times longer.
Ratings are on Stockfish's scale, so treat them as a guide rather than exact chess.com numbers.

The probability trainer has 417 question families across its ten topics, each a different problem. 15 of them present core ideas (binomial counts, "at least one", waiting for a first success, sampling without replacement, birthday-style matches, collecting every type, nobody getting their own, base-rate errors, fair random walks, races between events, drawing straws, arriving at a random time, keeping the better of two, Monty Hall and linearity of expectation) in many different everyday situations, so the skill is spotting what kind of problem it is. Every family was checked against enumeration or simulation. The app avoids any question type you have had in roughly your last 40 questions, and remembers past questions between visits.

Typing answers: one dot is a decimal point and two dots in a row make a fraction line (2..3 = 2/3). In probability practice any equal form counts (0.5 for 1/2); the conversion drills still ask for the form they name.

The counting topic includes typical combinatorics: stars and bars with conditions, multisets, distributions, partitions, anagrams, committees, rows and round tables with conditions, digits and PINs, binomial coefficients, points and lines, subsets, small lotteries, teams, divisors, grid routes and probability by counting.

Every question is meant for mental arithmetic only: answers stay below 1,000 over 1,000, powers stay small (denominators up to 729), choose numbers stay at 500 or less, and the working shows the mental route (for example, arranging COOKBOOK as C(8, 4) × C(4, 2) × 2).

Practice book: 145 hand-written problems (including work-backwards, fairness, table, Venn and expected-frequency styles; no questions that need several probabilities held in memory and compared) (multi-step dice games, card deals, bags, counting puzzles, conditional problems, tennis from deuce, bracelets, stairs and more) appear as their own question types, each checked by brute force. Like a book, a problem you have done is avoided until you have seen the rest.

Difficulty band: practice keeps to a middle level of mental arithmetic. Questions whose answer and working are trivial (like 1/2 from a 2) are skipped, and so are ones needing big products (like 39/51 × 26/50 = 169/425): answers stay below about 3,000 for numerator × denominator, counts stay at 1,000 or less, and the working never needs a number above 400 (round tens and powers of 10 aside).

Chess studio: Cal and Bea play in a natural style (sensible moves, with mistakes that miss something and the odd natural-looking blunder rather than random hangs). Natural Cal measured about 1,080 on the engine scale over 92 games against Dot (1350); Bea is set between two measured settings (663 and 817) to about 700. Pip keeps his earlier tuning for now. The weaker bots now take 1 to 3 seconds per move.

Market Making (Trading) is now a card trading game in the style of the Tradermath Trading Game: a hand of cards worth 2 to 14, some face up; quote a market as the maker or trade on the bots' quotes (rotational or open outcry); a 500 starting balance with affordability and short-cover rules; every card revealed and settled at the total; report your return each round. Easy, Medium (market events) and Hard (balance hidden).

Chess: Cal and Bea rarely miss an obvious win (a mate, or a capture when every quiet move is far worse): Cal about 2% of the time, Bea about 9%; their mistakes happen in subtler positions. Fixed Cal measured about 1,140 on the engine scale (30 games against Dot). Home: Reorder lets you drag the tiles within each section (by the ⠿ handle on a phone); the order is saved.

Code: the feedback dots now keep their meaning in dark mode (right place = black with a light ring, wrong place = white), with a key under the board. Sequences also appears in Maths (in the Maths colour) and its icon is no longer clipped. Puzzle Shelf removed. Kelly reworked: 12 different offers (some losing on average), choose a fraction to bet, see the expected value and the Kelly stake each time; scored by the share of the best growth rate captured, against a Kelly bettor on the same outcomes. New brain games in Training: Number memory (same, reverse, lowest-to-highest or highest-to-lowest; repeats handled), Mental rotation, True or false and Quick estimate.

Poker: a Hints on/off button on the table (it hides the win chance, the price of calling and your best-hand label); no avatar circles for the bots; cards use the standard two colours (hearts and diamonds red, spades and clubs black) in Poker and Blackjack. N-back replaced by Mental agility (left box: curved or sharp shape; right box: odd or even number; 60 seconds; reports your switch cost). Countdown moved from Maths to Training with its own colour. New icons for Colour clash (paint bucket), Blackjack, Poker and 24.

All three weak chess bots (Pip, Bea, Cal) now play in the natural style and rarely miss an obvious win (Cal about 2%, Bea about 9%, Pip about 21% of the time). Measured on the engine scale: Cal about 1,060 (57 games against Dot at 1350), Bea about 700 (506 games against Cal), Pip set between two measured settings (325 and 485) to about 400. Icons: Sequences shows 2 4 ? 8 (Maths only now), Poker's chip has a heart, Quick estimate is a plain ≈, Colour clash is two overlapping circles.

Brain games made more game-like (inspired by Elevate: points, speed bonuses, streak multipliers ×2/×3/×4, difficulty that rises with your streak). Mental agility now picks a fresh pair of rules every game (shape, colour, size, number parity or size, letter) with random arrow sides, shown on a rule card before you start. New arcade games: Falling numbers (tap the numbers that fit the rule before they land; 3 lives; a new rule every 8 hits) and Make the total (tap tiles that add up to the target; +2 s per total). Fixed: centred game boxes now have a real width (Falling numbers' play area had collapsed to zero width).

Word grid: tap a missed word at the end to see its path on the grid, numbered tile by tile (every listed word was checked to be makeable: 126,829 words over 3,000 grids). Typing q on a keyboard now enters the whole Qu tile.

Navigation: screens replace each other instead of adding browser history, and horizontal overscroll navigation is off, so swiping back or forward no longer moves between screens. Use the ‹ IQ button to go home.

Word grid scoring: points by length (3 letters 1, 4 letters 2, 5 letters 3, 6 letters 5, 7 letters 8, 8 letters 11, +3 for each extra letter), multiplied for rarer words (uncommon ×1.5, rare ×2), plus a bonus for awkward letters (+2 J, Q, X, Z; +1 K, V, W, Y). The pop-up shows the breakdown and found words show their points.

Globe: after each guess the text box stays selected on phones too, so the keyboard stays up for the next guess.
