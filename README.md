# termux-flood

HTTP stress runner untuk Termux. Python 3.9+, stdlib only, no pip install required.

## Install (Termux)

    pkg update && pkg upgrade -y
    pkg install -y python
    git clone https://github.com/<your-user>/termux-flood.git
    cd termux-flood

## Usage

    python flood.py --target http://example.org --threads 300 --seconds 60

Batch target:

    python flood.py --targets targets.txt --threads 200

Dry run (sanity check target, no flood):

    python flood.py --target http://example.org --dry-run

## Options

- `--target URL` — single target
- `--targets FILE` — one URL per line, `#` comments ok
- `--threads N` — worker threads, default 200
- `--seconds N` — auto-stop, default 0 (forever, Ctrl-C to stop)
- `--delay F` — sleep between requests per worker, default 0
- `--timeout F` — socket timeout, default 5.0
- `--method GET|POST|HEAD|MIX` — request method, default MIX
- `--body-size N` — POST body bytes, default 4096
- `--proxy URL` — single proxy, `http://` or `socks5h://`
- `--proxy-file FILE` — rotating proxy list
- `--ua-file FILE` — custom UA list
- `--dry-run` — 1 request, print status, exit
- `--json` — machine-readable stats

## Termux notes

- Background survival: `termux-wake-lock` before run, `termux-wake-unlock` after
- Battery: Termux is battery-unfriendly under load; keep screen off + charger
- If `socks5h://` proxy needed: `pkg install -y python-pip && pip install pysocks`
  (only dependency not in stdlib; skip if not using SOCKS)
- Logging: `python flood.py ... 2>&1 | tee flood.log`

## Legal

Only run against hosts you own or have written permission to test.
