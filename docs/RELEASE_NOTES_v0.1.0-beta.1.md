# 🚀 Phantom Power v0.1.0-beta.1 — Synthetic Power & Energy Simulation for Home Assistant

> ### ⚡ Beta Release Notice
> **Phantom Power advances to beta with v0.1.0-beta.1!**
>
> Following alpha validation of synthetic power simulation, Riemann sum energy accumulation, Device Registry linking, and visual editor synchronization, Phantom Power is promoted to beta.
>
> Community feedback is welcome. Please report any issues or edge cases with your configuration snippet and debug logs.

---

## 🌟 Highlights in v0.1.0-beta.1

### 1. Promotion to Beta
Phantom Power has stabilized across core features:
- **Synthetic Power Simulation:** Linear dimmer and fan speed scaling, standby draw, and multi-state/attribute matching.
- **Energy Accumulation:** Dual-engine Riemann sum integration with persistent state restoration across Home Assistant restarts and host reboots.
- **Device Registry Linking:** Automatic parent device resolution for both power and energy sensors.
- **Visual Web Editor & Local Sync:** Bi-directional configuration synchronization via authenticated Home Assistant webhooks.

### 2. AI-Driven Setup Guide (`AGENTS.config.md`)
Added comprehensive instructions in `examples/AGENTS.config.md` for AI coding agents and LLMs to assist users in discovering unmetered entities, applying appropriate power scaling models, structuring multi-stage rules, and creating aggregated energy groups.

### 3. Documentation & Script Improvements
- Fixed installation documentation references to point to `./scripts/install`.
- Streamlined release scripts for GitHub CLI compliance.

---

## 📋 What's Changed
- `chore(release)`: Promote Phantom Power to `v0.1.0-beta.1`.
- `docs(agents)`: Add `examples/AGENTS.config.md` guidelines for AI-driven Phantom Power configuration.
- `docs`: Update README documentation and installation script references.
- `chore(scripts)`: Clean up release automation scripts.

---

## 📦 Upgrading to v0.1.0-beta.1

### Via HACS
1. Open HACS in Home Assistant.
2. Select **Phantom Power** and click **Update**.
3. Restart Home Assistant to load the updated integration.

### Manual Installation
Sync the latest component files into your Home Assistant `/config` directory:
```bash
./scripts/install go /path/to/home-assistant/config
```
Then restart Home Assistant.
