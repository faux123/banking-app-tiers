# banking-app-tiers

Source-of-truth dataset mapping Android banking / authentication apps to the **Play Integrity tier** they enforce on rooted devices.

Consumed by [FauxClock](https://github.com/faux123/Faux123_KEP) (issue [#109](https://github.com/faux123/Faux123_KEP/issues/109)) for the v1.0.20 *tier-aware Banking Mode picker*: the app uses this dataset to tell users **upfront** whether enabling Banking Mode for a given app will actually work durably, or whether the app requires hardware-backed STRONG attestation that no rooted device can durably bypass post the April 10, 2026 RKP cutover.

## Tiers

| Tier | What it means | Durable on a rooted device? |
|---|---|---|
| `DEVICE_OK` | App accepts Play Integrity DEVICE verdict (or weaker). Will pass with PIFork + Shamiko/ZA + KSU profile umount. | ✅ Yes — durable |
| `STRONG_REQUIRED` | App enforces hardware-backed STRONG attestation. Requires unrevoked OEM keybox via TrickyStore — half-life of weeks post 2026-04-10 RKP cutover. | ❌ Not durable — keep an unrooted device for this app |
| `UNCLASSIFIED` | Not yet verified by maintainers. Community submissions land here. | Unknown |

## Data file

`tiers.json` — single canonical file, bumped via PR + GitHub release. Schema in [`schema/tiers.schema.json`](schema/tiers.schema.json).

```json
{
  "version": 1,
  "updated_at": "2026-04-26",
  "tiers": {
    "DEVICE_OK": [
      {"pkg": "com.chase.sig.android", "name": "Chase Mobile", "verified_at": "2026-04-26", "notes": "..."},
      ...
    ],
    "STRONG_REQUIRED": [
      {"pkg": "com.revolut.revolut", "name": "Revolut", "verified_at": "2026-04-26", "notes": "..."},
      ...
    ],
    "UNCLASSIFIED": []
  }
}
```

## Versioning + signing

- New `tiers.json` revisions are tagged via GitHub releases (`v1.x`).
- Each release artifact is signed with an ES256 key (same key infra as the FauxClock entitlement service — single signer, public key shipped in the FauxClock app).
- The companion file `tiers.json.sig` accompanies each release. FauxClock verifies the signature before trusting the data.
- App-side fallback: if remote fetch fails, the bundled snapshot in the FauxClock APK is used. The bundled snapshot is refreshed on each app release.

## Contributing a tier classification

1. Open an issue with: app name, package id, your verdict (`DEVICE_OK` / `STRONG_REQUIRED`), and **how you verified** (link to a Play Integrity probe screenshot, FauxClock dashboard logcat, etc.).
2. Maintainer triages, runs an independent verification on a clean rooted device, updates `tiers.json` via PR, ships a new release.
3. Community-submitted apps initially go into `UNCLASSIFIED` — promotion to `DEVICE_OK` or `STRONG_REQUIRED` requires maintainer verification.

## License

Data file (`tiers.json`) and schema: [CC0-1.0](LICENSE-CC0).
Documentation: [CC-BY-4.0](LICENSE-CC-BY).
