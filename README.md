<!-- readme:header-start -->
<!-- ha-marketplace:exclude-start -->
<p align="center">
  <img src="https://opengraph.githubassets.com/1/FaserF/ha-valetudo" alt="Valetudo Banner" width="100%">
</p>
<!-- ha-marketplace:exclude-end -->

# Valetudo

<!-- ha-marketplace:exclude-start -->
[![CI](https://img.shields.io/github/actions/workflow/status/FaserF/ha-valetudo/ci.yml?label=CI&style=flat-square)](https://github.com/FaserF/ha-valetudo/actions/workflows/ci.yml)
[![Downloads](https://img.shields.io/github/downloads/FaserF/ha-valetudo/latest/valetudo.zip?label=Downloads&style=flat-square)](https://github.com/FaserF/ha-valetudo/releases)
[![GitHub Release](https://img.shields.io/github/v/release/FaserF/ha-valetudo?style=flat-square)](https://github.com/FaserF/ha-valetudo/releases)
[![License](https://img.shields.io/github/license/FaserF/ha-valetudo?style=flat-square)](LICENSE)
[![Home Assistant Marketplace](https://img.shields.io/badge/HA-Marketplace-blue?style=flat-square)](https://my.home-assistant.io/redirect/marketplace_repository/?repository=FaserF/ha-valetudo&category=integration)
[![Add to Home Assistant](https://my.home-assistant.io/badges/config_flow_start.svg)](https://my.home-assistant.io/redirect/config_flow_start/?domain=valetudo)
[![Documentation](https://img.shields.io/badge/docs-Documentation-blue?style=flat-square)](https://faserf.github.io/ha-valetudo/)
<!-- ha-marketplace:exclude-end -->

Local cloud-free vacuum integration for Valetudo robots in Home Assistant.

## 🧭 Quick Links

[📖 Docs](https://faserf.github.io/ha-valetudo/) · [✨ Features](#-features) · [📦 Installation](#-installation) · [🐛 Issues](https://github.com/FaserF/ha-valetudo/issues) · [🏠 All HA Projects](https://faserf.github.io/hassio-addons/store/) · [🤝 Contributing](#-contributing) · [❤️ Support](#-support-this-project) · [📄 License](#-license)
<!-- readme:header-end -->

<!-- readme:docs-start -->
## 📖 Website, Live Demo & Documentation

> Explore the documentation at **[https://faserf.github.io/ha-valetudo/](https://faserf.github.io/ha-valetudo/)** — configuration guides, usage examples, and troubleshooting.

[🛡️ Security](https://faserf.github.io/ha-valetudo/security/)
<!-- readme:docs-end -->

<!-- readme:custom-start -->
> [!IMPORTANT]
> This is an **unofficial fork** of the [official Home Assistant Valetudo integration](https://github.com/Hypfer/hass-valetudo).
> Since the original repository often does not accept new Pull Requests, this fork was created to implement and maintain additional features for the community. This fork will be updated from the source branch, except the README.

This `custom_component` provides enhanced functionality for using Valetudo-enabled vacuum robots within Home Assistant.

## Features

### 🆕 Firmware Update Entity

Native Home Assistant firmware update support!

- View currently installed Valetudo version.
- Automatically check for the latest Valetudo releases from GitHub.
- Trigger firmware updates directly from Home Assistant via Valetudo REST API (with live status & progress percentage feedback).

### 🆕 MQTT Auto-Discovery

Easier setup with smart discovery!

- Automatically discover Valetudo robots on your network via MQTT.
- Robust filtering ensures that only Valetudo devices are identified, avoiding false positives with other MQTT devices like OpenWrt.

### Icons

<img alt="Logo" width="700" src="https://github.com/user-attachments/assets/00131949-896b-45f7-a994-5f8aa664713d" />

### 🆕 Room Selection

Select and clean specific rooms directly from Home Assistant.

- Dynamic "Select" entity populated from Valetudo map data.
- Built-in `valetudo.clean_room` service for easy automation (executed reliably via REST API).
- Supports multiple iterations per room.

### 🆕 Advanced Augmentations (Optional)

This integration provides extra sensors and controls for advanced users. **These are disabled by default** to keep your dashboard clean.

- **Consumables**: Native sensors for Main Brush and Filter endurance.
- **Extended Configuration**: Voice Volume slider and Carpet Boost switch (controlled via Valetudo REST API).
- **Network Diagnostics**: Separate sensors for Wi-Fi SSID and Signal Strength.
- **Improved Device Mapping**: Automatically normalizes and adds the robot's MAC address to the device registry for better network integration (e.g., with Fritz!Box or OpenWrt).

<img alt="Logo" width="700" src="https://github.com/user-attachments/assets/a6379c49-4e53-43c0-b914-1f92bcb61f6e" />

This can also for example be used together with <https://github.com/gjohansson-ST/response_as_sensor>

As an example, to get a sensor housing the current robot position with that custom_integration, you'd be using a template like this:

```text
{% set ns = namespace(found=false, data={}) %}
{% for entity in map_data.get('entities', []) %}
  {% if entity.get('__class') == 'PointMapEntity' and entity.get('type') == 'robot_position' %}
    {% set points = entity.get('points', []) %}
    {% if points | length >= 2 %}
      {% set angle = entity.get('metaData', {}).get('angle') %}
      {% set ns.data = {
        "type": "robot_position",
        "x": points[0],
        "y": points[1],
        "angle": angle
      } %}
      {% set ns.found = true %}
    {% endif %}
  {% endif %}
{% endfor %}
{{ (ns.data | to_json | to_json) if ns.found else 'unknown' }}
```

That double `to_json` might not be needed in your use-case (e.g. a script or similar).
It was just necessary to make `response_as_sensor` v1.0 happy.

Depending on your need, you might also want to use the jinja template to transform this data to a different format (e.g. CSV).
It doesn't have to be JSON. Refer to your local LLM for advice on that.

Also, if you use `response_as_sensor` don't forget to set the `Response variable` to `map_data`. That's easy to miss.

<!-- ha-marketplace:exclude-start -->
<!-- readme:custom-end -->

<!-- readme:install-start -->
<!-- ha-marketplace:exclude-start -->
## 📦 Installation

### Home Assistant Marketplace (fka HACS) (Recommended)

1. Open **Home Assistant Marketplace** (or **HACS**) in Home Assistant.
2. Search for **ha-valetudo** (or add `https://github.com/FaserF/ha-valetudo` as a custom repository).
3. Download the integration and restart Home Assistant.
4. Add the integration via **Settings → Devices & Services → Add Integration** (`valetudo`).

> 💡 **Browse all FaserF Home Assistant integrations & add-ons:** [https://faserf.github.io/hassio-addons/store/](https://faserf.github.io/hassio-addons/store/)

<!-- ha-marketplace:exclude-end -->
<!-- readme:install-end -->

<!-- readme:ecosystem-start -->
## 🌐 FaserF Ecosystem

Part of the **FaserF Home Assistant Ecosystem** — discover more integrations and Supervisor apps in the **[Unified HA Store](https://faserf.github.io/hassio-addons/store/)**.

[Store Listing](https://faserf.github.io/hassio-addons/store/ha-valetudo/) · [Browse All HA Apps & Integrations](https://faserf.github.io/hassio-addons/store/) · [Optional: HA Sentinel Docs](https://faserf.github.io/ha-sentinel/)
<!-- readme:ecosystem-end -->

<!-- readme:support-start -->
## ❤️ Support This Project

> I maintain this project in my **free time** — bug hunting, new features, and testing on real hardware. Every donation helps keep open-source projects independent and 100% free.

<div align="center">

[![GitHub Sponsors](https://img.shields.io/badge/Sponsor%20on-GitHub-%23EA4AAA?style=for-the-badge&logo=github-sponsors&logoColor=white)](https://github.com/sponsors/FaserF)&nbsp;&nbsp;
[![PayPal](https://img.shields.io/badge/Donate%20via-PayPal-%2300457C?style=for-the-badge&logo=paypal&logoColor=white)](https://paypal.me/FaserF)

</div>

More sponsorship options: [https://github.com/sponsors/FaserF](https://github.com/sponsors/FaserF)
<!-- readme:support-end -->

<!-- readme:footer-start -->
## 🤝 Contributing

Contributions, issues, and feature requests are welcome via the [issues page](https://github.com/FaserF/ha-valetudo/issues).

## 📄 License

Distributed under the [Apache-2.0 License](LICENSE).
<!-- readme:footer-end -->
