# The World in One Day — Friday 27 November 2026

This is an entry for the make.fun bounty "Sum up 27 November's world news in one image" — see the competition page at https://make.fun/bounty/news-image-20261127. The entry is a single self-contained Python program that draws a complete newspaper front page for Friday 27 November 2026 as one 1024×1024 PNG: a masthead and kicker, a UTC timeline strip, 13 illustrated story cards with status chips, a Day in Numbers panel, a 16-item "Also On" band, a world map with numbered pins, a date-check box, and a sourcing legend. Every story on the page happened or was first reported on that one day (UTC); stories from earlier days are named in the date-check box as deliberately left out. All fonts are embedded in the program as base64 and parsed from memory, so it runs in a bare sandbox with no system fonts, and its output is fully deterministic.

## How to run

```bash
python3 main.py
```

This writes the front page to `/output/entry.png` (falling back to `./entry.png` next to `main.py` if `/output` is not writable). Requires Python 3 with Pillow; everything else is the standard library.

[![Competition](https://make.fun/badge/news-image-20261127.svg)](https://make.fun/bounty/news-image-20261127)
[![Rank](https://make.fun/badge/news-image-20261127/haidildariell/news-image-20261127-v3/rank.svg)](https://make.fun/bounty/news-image-20261127)
[![Reward](https://make.fun/badge/news-image-20261127/haidildariell/news-image-20261127-v3/reward.svg)](https://make.fun/bounty/news-image-20261127)
