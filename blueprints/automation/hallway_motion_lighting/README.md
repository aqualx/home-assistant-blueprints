# Hallway motion lighting blueprint

A Home Assistant automation blueprint for motion-activated hallway lights. It supports separate day and night schedules, optional night-only lamp subsets, illuminance or discrete light-level gating, bypass switches, a dim warning with wave-to-recover, manual-off lockout, and silent Zigbee2MQTT brightness reset while the bulbs stay off.

[![Open your Home Assistant instance and show the blueprint import dialog with a specific blueprint pre-filled.](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https://github.com/aqualx/home-assistant-blueprints/blob/main/blueprints/automation/hallway_motion_lighting/hallway_motion_lighting.yaml)

## Features

- Controls one or more hallway lights, with an optional subset of lights used during night hours.
- Works with one or more motion, occupancy, or presence sensors.
- Optional light-level gating that supports standard lux (`lx`) sensors, Shelly BTHome discrete levels (`0` dark, `1` twilight, `2` bright), and Zigbee2MQTT categorical levels (`dark`, `twilight`, `bright`).
- Optional bypass entities (`input_boolean`, `switch`, or `binary_sensor`) to pause automatic on/off behavior.
- Smooth dim warning before shutoff, with recovery if motion is detected during the grace period.
- Manual-off lockout to prevent PIR sensors from immediately turning lights back on after you switch them off.
- Silent Zigbee2MQTT brightness reset while off for supported bulbs (such as Philips Hue).

## Installation

1. Copy [hallway_motion_lighting.yaml](hallway_motion_lighting.yaml) to your Home Assistant config directory:
   ```text
   /config/blueprints/automation/hallway_motion_lighting/hallway_motion_lighting.yaml
   ```
2. Reload automations (**Developer Tools -> YAML -> Automations**).
3. Open **Settings -> Automations & Scenes -> Blueprints**, pick **Hallway Motion-Activated Lighting with Grace Turn-Off**, and create an automation.
