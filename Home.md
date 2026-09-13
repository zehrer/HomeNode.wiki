# HomeNode — System Overview

HomeNode is a **local-first, privacy-preserving home automation ecosystem** built on open protocols. All processing runs on your own hardware. No cloud dependency. No data leaves your home.

---

## System Elements

| Component | Description |
|-----------|-------------|
| [HomeNode Server](HomeNode-Server) | Local server — IoT controller, rule engine, device management |
| [HomeNode Agent](HomeNode-Agent) | Local LLM running on the server — home automation intelligence and chat bot |
| [mHomeNode](mHomeNode) | iOS companion app — dashboard, device control, monitoring |
| [mChat / mChatCore](mChat) | Nostr-based chat — communication backbone for humans and agents |

---

## Architecture

See the [Architecture](Architecture) page for the full system diagram and how all components interact.

---

## Further Reading

| Page | Description |
|------|-------------|
| [Use Cases](Use-Cases) | Full list of planned features and automation scenarios |
| [Backlog](Backlog) | Ecosystem & Server feature backlog and roadmap items |
| [Protocols](Protocols) | Protocol reference: IP, Bluetooth, Thread, Matter, MQTT, LoRa… |
| [InfinityCube](InfinityCube) | InfinityCube sub-project |

---

*Part of the [zehrer](https://github.com/zehrer) open-source ecosystem.*
