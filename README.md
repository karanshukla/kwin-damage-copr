# kwin-damage-copr

Fedora's `kwin`, rebuilt with two upstream KWin merge requests, backported to the version Fedora
ships:

| Patch | Upstream | What it does |
|---|---|---|
| `0001-scene-clip-logical-repaints-to-each-view.patch` | [!10700](https://invent.kde.org/plasma/kwin/-/merge_requests/10700) | An effect that repaints one output no longer schedules a frame, with damage lying off-screen, on every other output. |
| `0002-backends-drm-send-FB_DAMAGE_CLIPS-for-rendered-frame.patch` | [!10663](https://invent.kde.org/plasma/kwin/-/merge_requests/10663) | Sends `FB_DAMAGE_CLIPS` for composited frames. |

Stock KWin sets `FB_DAMAGE_CLIPS` to 0 on every atomic commit, so the kernel treats every frame
as fully damaged: Intel's PSR2 / Panel Replay selective update refreshes the whole panel, and
drivers that copy or encode the framebuffer (USB display adapters, virtual GPUs) process all of
it. !10663 sends the damage KWin rendered, measured against the buffer the plane last
committed. It resolves the damage when the commit is submitted, so merged, dropped and modeset
commits fall back to a full update. Direct scanout, test commits, modesets and async flips always
get the full update.

!10700 applies to 6.8 unchanged. !10663 is written against master, where `DrmEglLayer` has been
merged into `DrmPipelineLayer`. The backport keeps the damage bookkeeping in 6.8's
`EglGbmLayerSurface`, and has `RenderView::paint()` return whether it painted so that a failed
paint counts as a full update. The note at the end of the patch's commit message lists the
changes. !10663 replaces the earlier patch from
[!3548](https://invent.kde.org/plasma/kwin/-/merge_requests/3548), which this COPR shipped up to
`fbdmg1`.

How panel self refresh and damage clips work, and why this saves power: <https://karanshukla.github.io/kwin-damage-copr/>

## Install

```
sudo dnf copr enable karanshukla/kwin-damage-copr
sudo dnf upgrade kwin kwin-common kwin-libs
```

Then log out and back in. Packages carry a `.fbdmgN` release suffix (`rpm -q kwin-libs`).
To go back to stock: `sudo dnf copr remove karanshukla/kwin-damage-copr && sudo dnf distro-sync kwin kwin-common kwin-libs`.

## How it updates

`.github/workflows/copr.yml` runs every 6 hours:

1. `stable-version.sh` asks Fedora's `fedora` + `updates` repos which kwin they serve now.
2. If COPR has no build of that version with this repo's `TAG` yet, `make-srpm.sh` downloads
   Fedora's source RPM, verifies its signature against the Fedora release key, adds the patches
   to the spec as `Patch900`, `Patch901`, … in file order, appends `.fbdmgN` to the release,
   runs the spec's real `%prep` (so the patches must apply with no fuzz on top of Fedora's own
   patches), and builds the SRPM.
3. `copr-cli` submits it to COPR and waits for the build.

A run fails, and GitHub emails, if the signature does not verify, a patch stops applying, or
the COPR build fails. A failed version is not retried on schedule; run the workflow by hand with
`retry`, or bump `TAG`.

When Fedora ships a new kwin, it can reach your machine a few hours before the patched build
does. The next `dnf upgrade` after the COPR build finishes puts the patches back. No repo
priority is set, so dnf never holds kwin back waiting for this repo.

To build the SRPM locally (on Fedora, or in `registry.fedoraproject.org/fedora:45`):

```
./make-srpm.sh "$(./stable-version.sh)" out
```

## When a patch stops applying

The COPR run fails with exit code 3, and Fedora's stock kwin installs in the meantime. The daily
watch routine then ports the patches: it rebases them in KWin's git from the last version that
built onto the new one, checks they apply on top of Fedora's patches, and opens a PR that
changes only the `.patch` files. `compile.yml` builds the whole package on that PR. Review it
and merge, and `copr.yml` builds the new version on the push to main.

## Maintenance

- **Patch changed or added:** patches are the `NNNN-*.patch` files in the repo root, applied in
  order of their number. Replace or add one, bump `TAG` (`fbdmg2` → `fbdmg3`), push.
- **New Fedora release:** add it to the matrix in `copr.yml` and the chroot to the COPR project.
- **COPR token:** the `COPR_CONFIG` secret in the `copr` environment (main only) is the contents
  of `~/.config/copr` from <https://copr.fedorainfracloud.org/api/>. It expires after 180 days:
  `gh secret set COPR_CONFIG --env copr -R karanshukla/kwin-damage-copr`.
- **Guard fails at startup:** GitHub blocks `pull_request_target` on public repos unless an
  Actions policy allows it. The repo policy "Allow pull_request_target for guard.yml"
  (Settings → Actions → Policies) does that; keep it if you rename or move `guard.yml`.
- **Upstream merge:** once Fedora's kwin ships both
  [!10663](https://invent.kde.org/plasma/kwin/-/merge_requests/10663) and
  [!10700](https://invent.kde.org/plasma/kwin/-/merge_requests/10700), stop the schedule and
  point users back at stock kwin. If only one of them lands, drop its patch and bump `TAG`.

See [SECURITY.md](SECURITY.md) for what is checked and what is trusted.

## License

GPL-2.0-or-later, the same as KWin, which the patches modify. See [LICENSE](LICENSE).
