# dalung-live

Latest photo from the Dalung construction site (Bali), refreshed automatically
from the on-site camera archive.

- Live page: https://pingec.github.io/dalung-live/
- `latest.jpg` — newest frame, 1600×900, replaced on every update
- `version.json` — which frame that is (site time, WITA) and when it was published

Publishing is a single-commit force-push on each update, so the repo stays ~1 MB
and git history never accumulates image blobs.
