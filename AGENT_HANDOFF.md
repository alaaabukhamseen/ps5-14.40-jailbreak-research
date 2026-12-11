# PS5 14.40 jailbreak research — handoff for the next AI

This documents everything done in this session so another AI (or you) can
continue without re-deriving the results.

## Bottom line (all negative)

**14.40 is patched, not uncalibrated.** Both renderer entry primitives this
repository has are gone on 14.40. There is no known path to a jailbreak on
this firmware from this tree.

| Primitive | 14.10 | your 14.40 | Result |
|---|---|---|---|
| FontFaceSet::load() UAF (313577 et al.) | `HIT-b19-s192-o0-n9` | clean — 4 shapes, 416 buffers | patched |
| Canvas `getContext()` UAF (CVE-2026-43720) | `same=DIFFERENT` → UAF | `same=SAME` → no UAF | patched |

Even if an entry point existed, **this repo is not a jailbreak on any
firmware.** Its own audit (`findings/PROGRESS_AUDIT.md`): kernel R/W 8/10,
*"Neither demonstrates controlled kernel corruption."*

## What was actually tested (the evidence)

All in `findings/state/14.40-ATTEMPT.md`:

1. **Fingerprint (zero risk)** — `WEBKIT=605.1.15`, `VERSION=17.0`,
   `FW=14.40`. `AppleWebKit/605.1.15` is a frozen string; matching it does
   NOT imply the same security state.
2. **FontFace UAF ruled out** — `p563.html` → `ALL-CLEAN-104`,
   `src/poc/p563i.html` → getter fired but clean, `src/poc/fontload.html`
   ×3 → `CLEAN-104`, `p590.html` → `UAF1-NOHIT`.
3. **Canvas UAF (CVE-2026-43720)** — `p593.html` → `re=1`, `inner=YES`,
   `outer=YES`, `same=SAME`, `FAIL-no-uaf`. Fixed behavior.
4. **Post-branch fix sweep (Stage B)** — 184 memory-safety WebKit commits
   since 2026-07-01; none that is both renderer-reachable AND detectable from
   JS on a retail build. Bug 331938 (`RenderMenuList::updateOptionsWidth()`
   text-transform UAF) probed directly via `src/poc/p332.html`: uninformative
   (free+read in one sync layout pass, nothing to observe).

## File layout

```
/home/mohd-hp/ps5-research/
├── AGENT_HANDOFF.md        # this file
├── repo/                   # cloned upstream (ZigZagBoi1/V14.00-v14.23-Research)
│   │   # shallow clone; our changes committed as one commit
│   ├── exploit/
│   │   ├── firmware/
│   │   │   ├── offsets/14.40.js        # all nulls, calibrated:false
│   │   │   └── calibration/14.40.js    # 14.10 geometry, calibrated:false
│   │   ├── native/
│   │   │   ├── resolve.js              # Mach-O base scanner
│   │   │   └── boot.js                 # module-base fallback + require_offsets gate
│   │   ├── main.js                     # loads resolve.js
│   │   ├── poc/
│   │   │   ├── p332.html               # bug 331938 probe (not run meaningfully)
│   │   │   ├── p563i.html              # instrumented reclaim test
│   │   │   ├── fontload.html           # font-load baseline
│   │   │   └── fingerprint.html
│   │   ├── host/
│   │   │   ├── host.py                 # HTTPS server 443/8443, /beacon/
│   │   │   ├── scripts/fakedns.py      # DNS redirector
│   │   │   ├── document/en/ps5/        # GENERATED site (do not hand-edit)
│   │   │   └── logs/beacons_*.log
│   │   ├── tools/
│   │   │   ├── make_site.py            # builds document/ from probes/
│   │   │   └── make_corpus.py          # upstream regression-test corpus (failed)
│   │   └── findings/
│   │       └── state/14.40-ATTEMPT.md  # full verdict + comparison tables
│   └── host.out                        # live server log
└── webkit-notes/                       # fetched WebKit fix patches (45M)
    ├── patches/*.patch                 # 131 patches downloaded
    └── candidates.tsv                  # 184 memory-safety commit candidates
```

## Network / server setup (recreate if needed)

- PC: `192.168.1.12` on `wlo1`
- PS5: static `192.168.1.60`, DNS both fields = `192.168.1.12`
- ufw inactive
- Server: `cd /home/mohd-hp/ps5-research/repo && sudo nohup python3 exploit/host/host.py --port 443 --dns --log > host.out 2>&1 &`
- Stop: `pkill -f "host.py --port 443"`
- Guide URL on PS5 browser: `https://192.168.1.12/document/en/ps5/`

After testing, reset the PS5 network to Automatic IP + Automatic DNS and run
Test Internet Connection.

## USB situation — could NOT write there

The 58 GB FAT32 USB (`/media/mohd-hp/USB DISK`, `/dev/sdb1`) is **corrupt**:
```
FAT-fs (sdb1): Volume was not properly unmounted. Some data may be corrupt.
FAT-fs (sdb1): error, corrupted directory (invalid entries)
Filesystem has been set read-only
```
The kernel keeps remounting it read-only. `fsck` would repair it but needs
`sudo` (a password is required on this machine; `sudo -n` fails).

**Work committed locally instead** at `/home/mohd-hp/ps5-research/repo`. To
make it portable to another AI, either:
- `fsck.vfat -a /dev/sdb1` (needs sudo), remount, copy the tree; or
- copy `/home/mohd-hp/ps5-research` to another drive / the 1TB disk
  (`/dev/sda2`, ext4, 930 GB, currently unmounted — mount read-write with
  sudo if you need the space).

## What a real continuation would take (honest)

This is **research, not assembly.** Manufacturing a 14.40 jailbreak needs two
unpublished 0-days:

1. **Renderer primitive** — a new unpatched memory bug in 14.40's WebKit.
   None found in the post-branch fix window.
2. **Kernel escalation + R/W** — no public kernel exploit for 14.40, no
   14.40 kernel dump, no debugging port on retail PS5.

To actually attempt it you'd need:
- A local WebKit build with ASan + a debugger (lldb) to reproduce the
  patched bugs and hunt siblings. Blocked on this machine: only 11 GB free
  disk, no `clang`/`cmake`/`ninja`. A debug+ASan WebKit tree needs 60–80 GB.
- Option: reclaim disk (~145 GB unaccounted between `df` and `du`), install
  `clang cmake ninja-build`, or use a ~100 GB cloud VM (~$ few dollars/week).

## Three honest options going forward

A. **Reclaim disk + build WebKit locally** — reproduce both patched UAFs under
   a debugger, learn the primitives, then hunt for siblings. Months, uncertain
   outcome, but it's the real starting line.

B. **Use a cloud VM** — skips the disk/compiler problem entirely; faster path
   to a buildable environment.

C. **Get a console on a firmware with a public jailbreak** — PS5s cannot be
   downgraded; check firmware before buying. This is the only way to actually
   *use* a jailbroken PS5 today.

If you want to keep going, start with A or B and I'll set up the exact clone
+ build commands and the ASan reproduction of both bugs we tested tonight.
