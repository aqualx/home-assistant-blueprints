# Bathroom lighting sync and auto-off blueprint

A Home Assistant automation blueprint for bathroom lights. It syncs a secondary mirror light with the main ceiling lamp during the day, delays auto-off while someone is in the room or showering, dims the light as a warning before shutting off, and resets Philips Hue brightness back to 100% while the bulb is still off via Zigbee2MQTT.

[![Open your Home Assistant instance and show the blueprint import dialog with a specific blueprint pre-filled.](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https://github.com/aqualx/home-assistant-blueprints/blob/main/blueprints/automation/bathroom_adaptive_lighting/bathroom_adaptive_lighting.yaml)

## Why this exists

Bathroom light automations tend to break in a few specific situations:

- PIR motion sensors cannot see through glass shower doors or curtains, so a basic motion timer shuts the lights off mid-shower.
- Turning on a bright mirror light automatically is useful during the day, but too bright at 3 AM.
- If an auto-off routine dims a Philips Hue lamp to 20% as a warning and then turns it off, the bulb saves 20% as its last level. Next time someone presses a physical wall switch bound directly to the bulb over Zigbee, the light comes on at 20% instead of full brightness.

This blueprint handles those cases and uses Zigbee2MQTT's `execute_if_off` option to reset the Hue bulb's stored brightness while it stays off, so there is no flash.

## Features

- Syncs an optional mirror or accent light with the primary light during daytime, leaves it off during the night window, and turns it off whenever the primary light is switched off manually.
- Uses optional motion, occupancy, or presence sensors to pause the countdown while the room is occupied and reset the timer on new movement.
- Supports three motion auto-on modes: `disabled` (default, for toggle switches), `night_only` (turns on a warm dim nightlight during night hours), and `always` (full light by day, nightlight at night, for push buttons). A 5-second lockout after manual shutoff stops PIR sensors from immediately re-triggering the light.
- Delays auto-off during a shower if relative humidity goes above your threshold or if an optional Home Assistant Derivative sensor sees humidity rising at `0.8 %/min` or faster, capped by a maximum shower delay and an optional post-shower buffer.
- Turns off the mirror light and dims the main light over 5 seconds before shutting off. Moving in front of the sensor or pressing a switch during the grace period restores the previous brightness (and the mirror light during daytime).
- Auto-discovers the primary light's Zigbee2MQTT topic from the Home Assistant device registry (`device_attr(..., 'identifiers')`). After turning the light off, it waits 1 second to make sure nobody re-entered the room, then sends `level_config.execute_if_off: true` and `{"state": null, "brightness": ...}` so the bulb restores 100% brightness without turning on.

## Requirements and hardware

- Home Assistant 2024.10 or newer (uses `triggers:`, `actions:`, and `action:` syntax).
- Zigbee2MQTT and the MQTT integration, if you want the silent brightness reset. Non-Z2M lights still work and simply skip the MQTT step.

### Why Zigbee2MQTT

Philips Hue lights are Zigbee devices, so pairing them directly to Zigbee2MQTT works without a Hue Bridge and lets you bind a Zigbee wall switch (such as the Shelly 2L Gen4 in detached mode) directly to the lamp. With Zigbee direct binding, the wall switch controls the light immediately with no delay, and keeps working even if Home Assistant is restarting or offline.

Because a direct-bound switch talks straight to the Hue lamp without going through Home Assistant, the lamp turns on at whatever brightness it last stored. Zigbee2MQTT exposes Hue's `level_config.execute_if_off` option over MQTT, which is what allows this blueprint to reset the bulb back to 100% while it remains off.

### Tested hardware

| Image | Role | Requirement | Tested / example hardware |
| :---: | :--- | :--- | :--- |
| <img src="https://www.zigbee2mqtt.io/images/devices/915005997901.png" width="72" alt="Philips Hue Xamento L" /> | Primary light (required) | Any HA `light` entity. Silent reset while off requires Zigbee2MQTT and a bulb that supports `level_config.execute_if_off`. | [Philips Hue Xamento L](https://www.philips-hue.com/en-gb/p/hue-white-and-colour-ambiance-xamento-large-ceiling-lamp/4116831P9) (White & Color Ambiance) |
| <img src="https://kb.shelly.cloud/__attachments/a_f3afcced7f1cfba6e36cf9013eda74dc2d61064d642e15270489e87971eda2eb/Shelly-2L-Gen4.jpg" width="72" alt="Shelly 2L Gen4" /> | Wall switch (optional) | Works with toggle switches, push buttons, or detached smart relays, including Zigbee Direct binding to the Hue lamp. | [Shelly 2L Gen4](https://www.shelly.com/products/shelly-2l-gen4) (detached relay keeping the bulb powered, Zigbee Direct bound to Hue) |
| <img src="https://www.zigbee2mqtt.io/images/devices/ZBMINIR2.png" width="72" alt="SONOFF ZBMINIR2" /> | Secondary light (optional) | Any HA `light` entity (mirror LED, vanity strip, or accent light). Leave blank for single-light rooms. | [SONOFF ZBMINIR2](https://sonoff.tech/product/diy-smart-switches/zbminir2/) driving the bathroom mirror LED |
| <img src="https://www.zigbee2mqtt.io/images/devices/SNZB-02D.png" width="72" alt="SONOFF SNZB-02D" /> | Humidity sensor (optional) | Any HA `sensor` with `device_class: humidity`. Leave blank to disable humidity-based shower hold. | [SONOFF SNZB-02D](https://sonoff.tech/product/gateway-and-sensors/snzb-02d/) |
| | Humidity derivative (optional) | Built-in HA [Derivative](https://www.home-assistant.io/integrations/derivative/) helper (`%/min`) based on the humidity sensor for fast shower detection. | Home Assistant Derivative helper (3 to 5 min time window) |
| <img src="https://www.zigbee2mqtt.io/images/devices/SBMO-103Z.png" width="72" alt="Shelly BLU Motion ZB" /> | Motion / occupancy sensor (optional) | One or more `binary_sensor` entities (`occupancy`, `motion`, or `presence`). | [Shelly BLU Motion ZB](https://www.shelly.com/products/shelly-blu-motion-zb), Aqara FP2 / P1, Hue Motion, etc. |

## How it works

### Everyday flow

```mermaid
flowchart TD
    subgraph S1["1. Entry"]
        Enter(["Switch pressed or motion detected"]) --> Time{"Day or night?"}
        Time -- "Daytime" --> DayOn["Main light ON\n+ mirror synced ON"]
        Time -- "Night" --> NightOn["Main light ON\n(mirror stays OFF)"]
    end

    subgraph S2["2. Stay-on logic"]
        DayOn --> Active
        NightOn --> Active
        Active["Room occupied?\n(timer paused)"] --> Timer["No motion\n(countdown starts)"]
        Timer -- "Motion detected" --> Active
        Timer -- "Timer ends" --> Shower{"Showering?\n(high humidity)"}
        Shower -- "Yes" --> Hold["Keep lights ON\nuntil steam clears"]
        Hold --> Warning
    end

    subgraph S3["3. Dim warning"]
        Shower -- "No" --> Warning["Mirror OFF\nMain light dims slowly"]
        Warning --> Grace{"Motion or switch\nduring grace period?"}
        Grace -- "Yes" --> Restore["Restore previous brightness\n+ mirror (if daytime)"]
        Restore --> Active
    end

    subgraph S4["4. Shutoff and Hue reset"]
        Grace -- "No" --> Off["Turn lights OFF"]
        Off --> Reset["Reset Hue to 100% via Z2M\nwhile OFF (no flash)"]
        Reset --> Ready(["Ready for next visit"])
    end

    classDef trigger fill:#3b82f6,stroke:#1d4ed8,color:#ffffff
    classDef action fill:#10b981,stroke:#047857,color:#ffffff
    classDef warn fill:#f59e0b,stroke:#b45309,color:#ffffff
    classDef decision fill:#6366f1,stroke:#4338ca,color:#ffffff

    class Enter,Ready trigger
    class DayOn,NightOn,Restore,Reset action
    class Warning,Hold warn
    class Time,Shower,Grace decision
```

Turning off the main wall switch manually at any point turns off the mirror light and stops the automation.

### Silent Hue brightness reset via Zigbee2MQTT

Dimming a Hue bulb to 20% before turning it off makes the bulb remember 20% on the next Zigbee Direct switch press. To avoid that, the blueprint updates the stored level after the bulb is already off:

```mermaid
sequenceDiagram
    actor You as Wall switch (Zigbee Direct)
    participant Hue as Philips Hue lamp
    participant HA as Home Assistant
    participant Z2M as Zigbee2MQTT

    rect rgba(245, 158, 11, 0.12)
        Note over Hue,HA: Warning and auto-off
        HA->>Hue: Dim to 20% (5s warning)
        Note over HA: Grace period ends with no motion
        HA->>Hue: Turn OFF
    end

    rect rgba(16, 185, 129, 0.12)
        Note over Hue,Z2M: Silent reset while OFF (no flash)
        HA->>HA: Wait 1s (confirm room is still empty)
        HA->>Z2M: Enable off-state updates (execute_if_off)
        HA->>Z2M: Set brightness = 100% with state = null
        Z2M->>Hue: Saves 100% internally (lamp stays OFF)
    end

    rect rgba(59, 130, 246, 0.12)
        Note over You,Hue: Next visit
        You->>Hue: Press wall switch
        Hue-->>You: Turns ON at 100% brightness
    end
```

## Installation

1. Copy [bathroom_adaptive_lighting.yaml](bathroom_adaptive_lighting.yaml) to your Home Assistant config directory:
   ```text
   /config/blueprints/automation/bathroom_adaptive_lighting/bathroom_adaptive_lighting.yaml
   ```
2. Reload automations (**Developer Tools -> YAML -> Automations**).
3. Open **Settings -> Automations & Scenes -> Blueprints**, pick **Bathroom Adaptive Lighting Sync & Safe Auto-Off**, and create an automation.

## Configuration

| Input | Default | Description |
| :--- | :--- | :--- |
| `primary_light` | *(required)* | Main ceiling smart light (e.g. Philips Hue). |
| `secondary_light` | `""` | Optional mirror or accent light synced during daytime. |
| `motion_sensors` | `[]` | Optional motion, occupancy, or presence sensor(s). |
| `motion_turn_on_mode` | `disabled` | `disabled` (toggle switches), `night_only`, or `always` (push buttons). |
| `humidity_sensor` | `""` | Optional bathroom relative humidity sensor (`%`). |
| `humidity_derivative_sensor` | `""` | Optional HA Derivative helper (`%/min`) for fast shower detection. |
| `night_start_time` / `night_end_time` | `23:00` / `06:30` | Window where mirror sync is skipped and night delay/nightlight apply. |
| `day_wait_before_dim` / `night_wait_before_dim` | `600s` / `180s` | Inactivity timeout after motion clears before the warning dim. |
| `dim_brightness_pct` / `grace_period_after_dim` | `20%` / `120s` | Warning dim brightness and recovery grace period. |
| `shower_humidity_threshold` | `65%` | Humidity threshold above which shutoff is paused. |
| `shower_max_delay` / `post_shower_buffer_seconds` | `3600s` / `300s` | Maximum shower hold time and extra buffer after humidity drops. |
| `default_restore_brightness_pct` | `100%` | Brightness silently restored via Z2M while the bulb is off. |
