# mHomeNode

## What It Is

**mHomeNode** is the native iOS companion app for the HomeNode ecosystem. It gives you direct control over your home from your iPhone — device control, dashboards, sensor readings, and notifications.

---

## Responsibilities

### Device Control
- Turn devices on/off, dim lights, adjust thermostats
- Read sensor data: temperature, humidity, air quality, motion, presence
- Battery status monitoring
- Firmware update management

### Dashboard & HMI
- Configurable room and device dashboard
- Ambient and environmental overview
- Scene activation
- Device grouping and zone management

### System Features
- Home scanning (discovers devices on the local network)
- Presence detection and proximity triggers
- Voice assistant integration
- Notification delivery for home events

---

## Relationship to mChat

mHomeNode handles **direct device control** over the local network. [mChat](mChat) + the [HomeNode Agent](HomeNode-Agent) handle **conversational interaction and group notifications** via Nostr.

The two apps are complementary:
- Use **mHomeNode** to control a specific device directly
- Use **mChat** to ask the Agent to do something or receive proactive alerts in a shared group

---

## Repository

| Repository | Description |
|------------|-------------|
| [zehrer/mHomeNode](https://github.com/zehrer/mHomeNode) | iOS app source |

---

## Related

- [Architecture](Architecture) — how mHomeNode fits in the full system
- [HomeNode Server](HomeNode-Server) — the server mHomeNode talks to
- [mChat](mChat) — the companion chat app with the Agent bot
