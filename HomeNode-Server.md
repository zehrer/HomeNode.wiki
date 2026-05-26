# HomeNode Server

## What It Is

The HomeNode Server is the **local home automation hub** — the central node that runs on your own hardware inside your home network. It manages all connected devices, runs automations, and hosts the [HomeNode Agent](HomeNode-Agent).

Nothing leaves your home. No cloud required.

---

## Responsibilities

### Device & Protocol Management
- Connects to IoT devices via Matter, Thread, MQTT, CoAP, Zigbee, Z-Wave, BLE, and more
- Acts as a cross-protocol bridge (e.g. a Matter controller that also talks MQTT)
- Handles device discovery and secure onboarding
- Manages firmware updates

### Automation Engine
- Rule engine for conditional automations (*"if motion detected after 22:00, turn on hallway light"*)
- Local scheduler (time-based automations without cloud dependency)
- Scene management
- Home / room / zone management
- Device grouping

### Intelligence & Monitoring
- Hosts the [HomeNode Agent](HomeNode-Agent) (local LLM)
- Health monitoring of all connected nodes
- Presence detection and proximity triggers
- Home presence simulation (anti-burglary lighting patterns)
- Audit trail and user log
- Face and animal recognition (local, on-device)

### Communication
- Exposes a local REST / MQTT API consumed by [mHomeNode](mHomeNode)
- Provides the HomeNode Agent with home state context
- Routes events to the Agent for Nostr / mChat notification delivery

---

## Repositories

| Repository | Description |
|------------|-------------|
| [zehrer/HomeNode](https://github.com/zehrer/HomeNode) | Main repo — sub-projects and documentation |
| [zehrer/HomeNodeServer](https://github.com/zehrer/HomeNodeServer) | Server runtime |

---

## Related

- [Architecture](Architecture) — how the server fits in the full system
- [HomeNode Agent](HomeNode-Agent) — the LLM that runs on the server
- [mHomeNode](mHomeNode) — iOS app that controls the server
- [Use Cases](Use-Cases) — full feature list
