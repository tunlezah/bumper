# Third-party sources

Reference copies of other projects, kept for research. **Nothing here is imported, installed, built, tested or shipped by Bumper.** The Docker image copies only `bumper/` and `create_certs/`; the test suites collect only `tests/`.

## deebot-client

| | |
|---|---|
| Path | `third_party/deebot-client/` |
| Upstream | https://github.com/DeebotUniverse/client.py |
| Version | release tag `18.7.0`, commit `4ffed4097bf1169bdc8d9d5c051fd77cbe4d856c` (2026-10-16) |
| Why this version | It is the release Home Assistant's `ecovacs` integration pins (`deebot-client==18.7.0` in its `manifest.json`, checked 2026-11-14) |
| Licence | GPL-3.0-or-later (`third_party/deebot-client/LICENSE.txt`); author Robert Resch and contributors |
| State | **Unmodified.** The directory is the exact output of `git archive 18.7.0` |

It is the client library that drives a robot through Bumper from Home Assistant. It is here so that the client-side changes described in `research.md` section 16 (auto-empty station, air freshener and mopping for the DEEBOT T9+) can be read and planned against the exact code Home Assistant runs.

Notes for anyone working with the copy:

- 210 of its files are symbolic links: one hardware definition per device class under `deebot_client/hardware/`, most of them links to a shared definition (for example `lhbd50.py` → `um2ywg.py` → `x5d34r.py`). Check the repository out with symlink support.
- It cannot be installed from this directory without a Rust toolchain (the build backend is `maturin`; `src/` holds Rust code for map handling). It requires Python 3.14. To run it, install the published wheel: `pip install deebot-client==18.7.0`.
- Some of its dotfiles (`.codecov.yml`, `.pre-commit-config.yaml` and others) match this repository's `.*` ignore rule and were added with `git add -f` so the copy is complete. Its nested `.github/` workflows are inert here; GitHub only reads the root `.github/`.

To check that the copy is unmodified, compare its tree with the upstream tag. With a clone of upstream at hand:

```bash
git -C <upstream-clone> rev-parse '18.7.0^{tree}'
```

```bash
git rev-parse HEAD:third_party/deebot-client
```

Both print the same tree id, `3fb8cf66bc7b701543788e04fb0bab28815dcc2d` (checked when the copy was added).

One file, `deebot_client/hardware/n9f2g8.py`, has Windows line endings upstream. It is stored byte-for-byte here; if git ever reports it as modified, that is line-ending normalisation, not a content change.

To update: delete the directory, extract the new tag with `git archive <tag> | tar -x -C third_party/deebot-client`, `git add -f` it, and update this table.
