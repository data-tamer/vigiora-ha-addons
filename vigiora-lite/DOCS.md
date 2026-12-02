# Vigiora Lite

Vigiora Lite runs Vigiora Server inside Home Assistant. It finds your IP
cameras, records them, shows them live and in playback, and sends alerts
(with the AI Guardian, on Vigiora's cloud AI). It is the same Vigiora
Server as the Linux, Windows and macOS installs, with defaults made for a
Raspberry Pi that also runs Home Assistant.

## Install

1. Settings → Apps (called Add-ons before Home Assistant 2026.6) → the
   store → ⋮ → Repositories, add
   `https://github.com/data-tamer/vigiora-ha-addons`.
2. Open **Vigiora Lite**, click **Install**, then **Start**. Turn on **Show
   in sidebar** if you want a **Vigiora** entry in Home Assistant's sidebar.
3. Click **Open Web UI** (or **Vigiora** in the sidebar). The first visit
   asks you to create the admin account, then the setup wizard helps you
   add cameras.

Nothing else to set up: Vigiora already sees Home Assistant's devices
(Settings → Integrations → Home Assistant → Devices; choose what Vigiora
may read or control).

## Where Vigiora opens

Vigiora opens in its own browser tab at `http://<your Home Assistant
address>:8080`. The **Vigiora** sidebar entry opens that tab. Vigiora is not
shown inside the Home Assistant frame because live video (WebRTC) and
recordings need their own address.

Away from home, turn on remote access in Vigiora (Settings → Remote
access) and use your `https://<name>.vigiora.com` address, or the phone
app. Home Assistant's own remote access (Nabu Casa) does not carry
Vigiora.

## Recordings: use an SSD

Recordings are written all day. A microSD card wears out quickly under
that load and can take Home Assistant down with it. On a Raspberry Pi, run
Home Assistant from a USB or NVMe SSD (Settings → System → Storage → Move
data disk), or keep recordings on a separate disk mounted under `/media`
and point **Recordings folder** at it.

| Option | Default | |
|---|---|---|
| Recordings folder | `/media/vigiora` | Under `/media` or `/share`. Visible in Home Assistant's Media browser. |

Recordings are not part of Home Assistant backups (they are too big); the
Vigiora database and settings are (the add-on stops for a moment while a
backup is taken, so the database is consistent).

## What "Lite" means

- Postgres is sized small (32 MB shared buffers), and continuous audio
  analysis is off. Recording, motion detection, alerts and the cloud AI
  work as usual.
- Heavy on-device AI (GPU runners) is not available in the add-on. Cloud AI
  and Vigiora add-ons work.
- Idle, with no cameras, Vigiora Lite uses about 140 MB of memory and
  well under 1 % CPU on a Raspberry Pi 5. Each
  recorded camera adds an ffmpeg process (stream copy, little CPU).

## Updates

Home Assistant updates Vigiora Lite (Settings → Apps → Vigiora Lite →
Update). Vigiora's own updater is off; System → Software update says so.

## Network

The add-on uses the host network, so Vigiora can discover cameras (ONVIF,
mDNS) and reach them directly. It uses these ports on the Home Assistant
host:

| Port | Use |
|---|---|
| 8080/tcp | Vigiora web app and API |
| 8555/tcp+udp | Live video (WebRTC) |
| 8099/tcp | The sidebar page |
| 8443/tcp | Remote access (the Vigiora cloud relay and your router reach Vigiora here; TLS) |
| 41651/udp | Vigiora remote access (mesh) |
| 127.0.0.1 only: 1984, 8554, 5433+ | go2rtc and the database, never on the network |

The Frigate add-on publishes 8554 and 8555 by default: if you run both,
change Frigate's ports in its Network settings.

## Home Assistant

- **Home Assistant devices in Vigiora**: automatic (through the Supervisor).
- **Vigiora cameras and alerts in Home Assistant**: Settings → Integrations
  → Home Assistant → Set up → connect this Home Assistant, then follow the
  steps (the Vigiora integration from HACS and an API key).

## Help

https://vigiora.com/docs · https://www.reddit.com/r/vigiora
