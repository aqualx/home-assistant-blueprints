# Home Assistant blueprints

Personal collection of Home Assistant automation blueprints for everyday smart home control. Every blueprint here is tested in a live Home Assistant setup using local devices (Zigbee2MQTT, Philips Hue, Shelly, and SONOFF), with optional inputs so they can be adapted to simpler setups.

## Blueprints

| Blueprint | Short description | Documentation | Import |
| :--- | :--- | :--- | :---: |
| [Bathroom adaptive lighting](blueprints/automation/bathroom_adaptive_lighting/bathroom_adaptive_lighting.yaml) | Syncs a mirror light with the main bathroom lamp during daytime, holds auto-off while occupied or showering, dims as a warning with recovery, and resets Philips Hue brightness via Zigbee2MQTT while off. | [README](blueprints/automation/bathroom_adaptive_lighting/README.md) | [![Import](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https://github.com/aqualx/home-assistant-blueprints/blob/main/blueprints/automation/bathroom_adaptive_lighting/bathroom_adaptive_lighting.yaml) |
| [Hallway motion lighting](blueprints/automation/hallway_motion_lighting/hallway_motion_lighting.yaml) | Turns hallway lights on with motion using separate day and night schedules, optional night-only lamp subsets, lux or discrete light-level gating, bypass switches, dim warning, and silent Z2M brightness reset. | [README](blueprints/automation/hallway_motion_lighting/README.md) | [![Import](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https://github.com/aqualx/home-assistant-blueprints/blob/main/blueprints/automation/hallway_motion_lighting/hallway_motion_lighting.yaml) |

## How to import

- Click an **Import** button in the table above to open the blueprint directly in your Home Assistant instance.
- Or copy a folder from `blueprints/automation/` into `/config/blueprints/automation/` and reload automations under **Developer Tools -> YAML -> Automations**.

## Requirements

- Home Assistant 2024.10 or newer (`triggers:`, `actions:`, and `action:` syntax).
- Zigbee2MQTT and the MQTT integration are only needed for the silent off-state brightness reset on supported bulbs (such as Philips Hue). Other lights still work and skip that step.

## Repository layout

```text
blueprints/
└── automation/
    ├── bathroom_adaptive_lighting/
    │   ├── bathroom_adaptive_lighting.yaml
    │   └── README.md
    └── hallway_motion_lighting/
        ├── hallway_motion_lighting.yaml
        └── README.md
```

## License

[MIT](LICENSE)
