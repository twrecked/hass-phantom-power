# 🚀 Phantom Power v0.1.0 — Synthetic Power & Energy Simulation for Home Assistant

> ### 🎉 Stable Release Notice
> **Phantom Power v0.1.0 marks the first official stable release!**
>
> Following alpha and beta validation across real-world Home Assistant installations, Phantom Power is now officially generally available (GA). All core capabilities—synthetic power modeling, Riemann sum energy accumulation, Device Registry linking, and visual web editor synchronization—are confirmed stable and production-ready.

---

## 🌟 Highlights in v0.1.0

### 1. Synthetic Power Simulation (`power_sensors`)
Generate realistic wattage metrics for unmetered devices without manual template sensors:
- **Linear Dimmer & Fan Scaling:** Smoothly scales power consumption proportionally with light brightness (0–255) or fan speed percentage (0–100%).
- **Standby & Idle Draw:** Accurately models resting parasitic power (`standby_power`) when switched off.
- **Multi-State & Attribute Rules:** Match complex device states (e.g., thermostat stages, appliances, multi-speed equipment) to specific wattages with case-insensitive comparisons.
- **Electrical Jitter Simulation:** Realistic noise simulation (`variance`) generates natural electrical fluctuations for active loads.

### 2. Dual-Engine Energy Accumulation (`energy_sensors`)
Direct Riemann sum integration from continuous Watts into cumulative `kWh`:
- **Dual-Engine Precision:** Integrates immediately upon power state transitions and runs a periodic 30-second background tick so constant steady loads accumulate accurately without stalling.
- **Persistent State Restoration:** Restores cumulative kWh across Home Assistant restarts and host reboots with null-safe handling.
- **Native Energy Dashboard Integration:** Fully compliant with Home Assistant's long-term statistics (`state_class: total_increasing`, `device_class: energy`).
- **Reset Service:** Built-in `phantom_power.reset_energy` service to zero or recalibrate accumulators.

### 3. Device Registry Linking
Synthetic sensors attach directly to parent devices in Home Assistant:
- Both power and energy sensors support `link_device: true` (default), automatically resolving parent devices from the source entity.
- Prevents cluttering the Entities dashboard with unassigned or orphaned entities.

### 4. Power Group Aggregation (`group_sensors`)
- Aggregate multiple power sensors into unified wattage monitors (e.g., *Kitchen Lights*, *Entertainment Center*, *HVAC*).
- Directly feed group outputs into Phantom Energy sensors for category-level energy tracking.
- Diagnostic attributes provide member wattage breakdowns and active device counts.

### 5. Interactive Visual Web Editor & Webhook Sync
- **Hosted Cloud Builder:** Run instantly at **[https://phantom-power-dot-twrecked-tools.nn.r.appspot.com](https://phantom-power-dot-twrecked-tools.nn.r.appspot.com)**.
- **Local Mode:** Run completely offline via `python main.py` in `phantom-power-editor/`.
- **Bidirectional Sync:** Authenticated webhook integration automatically loads candidate devices from Home Assistant and saves configuration updates directly to disk with instantaneous `phantom_power.reload`.

### 6. AI Agent Configuration Guidelines
- Built-in guidance in `examples/AGENTS.config.md` helps LLMs and coding agents inspect Home Assistant environments, suggest realistic wattage rules, and generate clean YAML configurations.

---

## 📋 What's Changed
- `chore(release)`: Promote Phantom Power to stable `v0.1.0`.
- `chore(manifest)`: Update integration version to `0.1.0`.
- `docs`: Add `v0.1.0` release notes and update README version badges.
- `docs(changelog)`: Add `0.1.0` GA release notes entry.

---

## 📦 Upgrading to v0.1.0

### Via HACS (Recommended)
1. Open **HACS** in Home Assistant.
2. Select **Phantom Power** and click **Update**.
3. Restart Home Assistant to load the updated integration.

### Manual Installation
Sync the updated component files to your Home Assistant configuration directory:
```bash
./scripts/install go /path/to/home-assistant/config
```
Then restart Home Assistant.
