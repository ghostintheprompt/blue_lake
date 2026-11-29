# Blue Lake Studio Punch List

## Completed

- [x] Add a slow emerald/blue lava-lamp backdrop with decorative-only layers, dark control panels and a static reduced-motion fallback (October 26). TypeScript and production build pass; desktop and narrow preview checked in dry-run mode.

- [x] Add a repo-level punch list for the next studio-control tranche.
- [x] Add LAN discovery for configured Fire TVs and local ADB candidates.
- [x] Add display health checks for TCP reachability, ADB state, authorization,
  and device metadata.
- [x] Add Capture One, DaVinci, Client Review, Room Ready, and Sleep Room
  presets.
- [x] Add keyboard shortcuts and a compact quick deck suitable for Stream Deck
  style mapping.
- [x] Add a more controller-like dashboard flow with discovery, presets, and
  diagnostics available from the main surface.
- [x] Document `.env` knobs for discovery limits, explicit IP lists, launch
  targets, and review URLs.
- [x] Add an open-source-safe testing guide with dry-run, API, armed-local,
  media, and pre-commit privacy checks.
- [x] Replace committed example addresses with reserved documentation IPs so
  real studio network details stay only in ignored local config.

## Needs Physical Studio Validation

- [ ] Confirm real ADB behavior against the two actual Fire TVs.
- [ ] Confirm each TV accepts the pairing prompt and persists authorization.
- [ ] Confirm preferred receiver app package names for Capture One proofing and
  DaVinci/client review.
- [ ] Tune presets around the real room routine after one tether session and one
  Resolve review session.

## Later Polish

- [ ] Add a native macOS menu-bar wrapper if the browser quick deck becomes a
  daily-use tool.
- [ ] Add Stream Deck profile export once final shortcuts and presets settle.
- [ ] Add saved room profiles for alternate monitor layouts.

## October 26 TV cleanup research

Michael identified TV debloating as the original need. Current Blue Lake implements studio display control, not package cleanup. Read-only comparison of local Downloads/cleanyourtv-main and Downloads/miproja1-master completed. No downloaded scripts executed and no TV contacted.

- [ ] Add a separate TV Cleanup workspace alongside existing studio controls.
- [ ] Start with read-only inventory: model, OS/build, Android user, installed/enabled/disabled packages and relevant Home/Settings/input handlers. Keep real device inventory private.
- [ ] Build a model/build-specific reviewed plan. Package lists are suggestions, not proof a package is safe to disable on another firmware. Preserve Settings, input switching, ADB and the studio's receiver/casting dependencies.
- [ ] Persist original package states before mutation, bind the plan to the exact device/user/build, and refuse execution if the snapshot cannot be saved. Disable selected packages rather than uninstalling.
- [ ] Read package state back after each action. Record refused, unchanged and changed outcomes separately; process exit success alone is insufficient.
- [ ] Restore only changes made by that recorded plan; retain packages that were already disabled. Refuse broad guessed restoration without a baseline.
- [ ] Add post-reboot comparison for packages the firmware re-enables, without automatic repeated disabling.
- [ ] Add measured before/after checks for storage, memory and responsiveness, with sample conditions. Do not claim privacy or performance gains from package names alone.
- [ ] Test parser, plan validation, failed saves, partial execution and restoration against fixtures before optional real-TV validation.

CleanYourTV references: tools/disable.sh saves recovery state before mutation and queries actual resulting state; tools/restore.sh uses tools/recovery.py. Its no-record restore falls back to enabling the whole list; Blue Lake should instead require its baseline. Fire TV examples describe firmware-specific protected packages, boot-time re-enabling, and stock-launcher dependencies for Settings/input control. These are contributor records, not validation on Michael's TVs. MIT license: preserve attribution if code is reused.

Projectivy reference: miproja1-master contains JSON device configuration and distribution metadata, not launcher implementation source. generic.v2.json includes Xiaomi-specific uninstall/install lists and remote artifact URLs. Learn the device-profile schema; do not import its mutations or auto-download artifacts. No launcher replacement promise for Fire OS without verification on the exact device.
