![Tank Team](./assets/hero.svg)

### [**⬇ Tank Team (v1.7.3) Standalone Distribution Notes (`./docs/RELEASE.md`)**](./docs/RELEASE.md)

> **Binary Archive:** Open the **Website link (`↗`)** in the top-right `About` section.

---

# Tank Team — Client Plugin & Configuration Pack (v1.7.3 · Windows 10/11 x64)

Modular client extension and configuration loader for **Tank Team** (`v1.7.3`) on 64-bit Windows (`BepInEx / Fabric / Forge` compatible).

> **⬇ Official Release Package (`v1.7.3`):** Click the clickable **Website link (`↗ Website`)** in the **top-right `About` section** of this repository to open the `Tank Team` download portal (`tank-team-mod-v1.7.3-x64.zip`).

---

## Plugin & Loader Architecture (`Tank Team` v1.7.3)

- **Drop-In Loader Compatibility** — automatic version and dependency verification at startup.
- **In-Game Configuration UI** — adjust quality-of-life tweaks, UI panels, and keybinds without restarting the client.
- **Clean Co-Op & Singleplayer Sync** — lightweight runtime footprint (`./core/` & `./profiles/`).

---

## Default Configuration Profile (`./profiles/tank_team_mod.json`)

```json
{
  "package": "tank-team-mod",
  "target": "Tank Team",
  "version": "v1.7.3",
  "build_salt": "0x3F7FF4",
  "runtime": {
    "architecture": "win64_x86_64",
    "renderer_sync": "borderless_180hz",
    "auto_verify_sha256": true,
    "hot_reload": true
  },
  "keybinds": {
    "toggle_panel": "VK_INSERT",
    "reload_preset": "VK_F6",
    "safe_unload": "VK_END"
  }
}
```

## Repository Layout

```text
tank-team-mod/
├── profiles/
│   └── tank_team_mod.json        # Default runtime parameters & keybind presets
├── core/
│   ├── tank_team_mod_core.cpp    # 64-bit initialization & signature resolver
│   └── telemetry_hud.hpp      # Frame pacing & viewport composition helpers
├── .gitignore                 # Build artifacts & intermediate cache exclusions
├── LICENSE                    # Apache-2.0 Open-Source License
└── README.md                  # Package documentation & setup instructions
```

---

## Deployment & Package Guide (`Windows 10/11 x64`)

- **Release Archive:** `tank-team-mod-v1.7.3-x64.zip` (`v1.7.3`)
- **SHA-256 Checksum:** `9e7e80f8920aaec6e3cd5d4ee606f60f349d8df08a27debc4ced5b3c04b56f95`
- **Setup:** Click the official release link in the **top-right `About` sidebar** (`↗ Website`), select either the **preset module** button or the **Portable `.ZIP` Archive**, and launch `Tank Team`.

---

## Package Specifications

| Field | Value |
| :--- | :--- |
| **Package** | `Tank Team` (`tank-team-mod`) |
| **Version** | `v1.7.3` (Build `0x3F7FF4`) |
| **Platform** | Windows 10 / Windows 11 (`x86_64`) |
| **Archive** | `tank-team-mod-v1.7.3-x64.zip` *(see `↗ Website` link in `About`)* |
| **SHA-256** | `9e7e80f8920aaec6e3cd5d4e...` |
| **License** | `Apache-2.0` |

---

## Desktop Overview & Module Preview (`v1.7.3`)

![Tank Team Interface](./assets/interface_preview.svg)

---

## Indexed Queries & Topics

`tank team` · `tank team mod` · `tank team v1.7.3` · `tank team windows 11` · `tank team x64` · `tank team download` · `tank team github` · `tank team 2026` · `tank team portable` · `tank team setup` · `tank team config` · `tank team release`
