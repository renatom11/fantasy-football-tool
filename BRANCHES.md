# fantasy-football-tool: branch guide
Written 2026-12-26 against `claude/fantasy-draft-rankings-r5665l` at `da15189` (2026-09-05). 1 branch read. Branches move; check the sha.

This file lives on its own branch, `docs/branch-guide`. No other branch was changed to write it, and nothing in the repository was run.

## In short
A draft helper for fantasy football. It shows where ESPN's draft order disagrees with the wider market, so you know who will fall to you and who you would have to overpay for. The result is **Draft Delta Board**, a single web page with ESPN's top 200 for a 12-team PPR league. There is only one branch, `claude/fantasy-draft-rankings-r5665l`, which is the default. The data is a snapshot from 4 and 5 September 2026, so it is out of date for any later draft.

## The main branch

### The board
`viewer/board.html` is one file with its data inside. For each player it shows:

- **WAIT, HURRY or FAIR.** WAIT (green) means ESPN drafters take the player later than the market does. HURRY (red) means earlier. FAIR means within 3 picks. The number on the tag is weighted by draft position, so a gap in round 1 counts for more than one in round 12.
- **Which market to compare with:** 4for4, Draft Sharks, Underdog, or the average of the three. "ADP" is average draft position.
- **Status and details:** a health label, the player's role and a short researched note with links, for all 200 rows, as of 5 September.
- **Your pick lines:** choose your draft spot from 1 to 12 and the board marks where each of your snake-draft picks falls.
- Tapping a player crosses them off. That, your spot and your market choice are kept in the browser. "Start over" resets everything.

### The scripts
All Python 3, standard library only.

| Path | What it does |
| --- | --- |
| `src/ffdraft/names.py` | Makes names, teams and positions match between sources |
| `src/ffdraft/load.py` | Reads exports with different column names |
| `src/ffdraft/compare.py` | Command-line table of ESPN against a consensus list |
| `src/ffdraft/espn.py` | Fetches ESPN's ranks and ADP from its undocumented public endpoint, or prints the request so you can save the answer by hand |
| `scripts/build_board_data.py` | Joins ESPN, the three markets and the notes into `out/board.json` |
| `scripts/build_site.py` | Wraps `viewer/board.html` into `site/index.html` |
| `data/raw/` | The exports as they were taken |
| `data/notes/` | The researched player notes, with sources |
| `.github/workflows/pages.yml` | Publishes the board to GitHub Pages |

### How to run it (not run for this guide)

```sh
# the board: open viewer/board.html or site/index.html in a browser

# rebuild the joined data (the out/ folder is not in git, so make it first)
mkdir -p out
python3 scripts/build_board_data.py
python3 scripts/build_site.py

# the older command-line comparison
python3 -c "import sys; sys.path.insert(0,'src'); from ffdraft.compare import main; main()" \
  --consensus data/raw/consensus_adp_2026-08-25.csv --espn data/raw/espn_2026-08-26.csv --top 40
```

**One step is by hand:** `build_board_data.py` writes `out/board.json`, but nothing in the repo puts that into the page. The data sits in the `const DATA = ...` line of `viewer/board.html` and has to be replaced there before `build_site.py`.

There are no automated tests.

### State
- Finished for the September 2026 draft.
- The ESPN numbers were read off a screen recording of the draft room, because the endpoint could not be reached. The repo says to spot-check them.
- Nine rows are head coaches, an optional ESPN position that no market lists, so they have no tag.
- Pages has to be switched on once in the repo settings (source: GitHub Actions). Whether it is on was not checked.

## Worth a look
- **The README is behind the board.** It describes a "Consensus" market from late August, a 10-team league with the first pick, and says that pick markers were removed and that the Pages workflow only runs by hand. The board now uses 4for4, Draft Sharks and Underdog, is set to 12 teams, has pick lines again, and deploys when the viewer changes. Follow this guide or the help text on the board.
- For next season: replace the files in `data/raw/` and `data/notes/`, change the file names at the end of `build_board_data.py`, and put the new data into the page.
