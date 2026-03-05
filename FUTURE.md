# FUTURE.md — ntrip_client

> ROS2 NTRIP client node that connects to an NTRIP caster to receive RTCM differential GPS corrections and publishes them as ROS messages; optionally forwards NMEA GGA sentences to the caster for VRS (Virtual Reference Station) support.
> Last updated: 2026-03-05

## Purpose
Provides RTK/DGPS corrections to onboard GPS receivers by fetching RTCM data from an NTRIP caster over TCP/SSL. Corrections are published as ROS messages for GPS driver packages (e.g., Microstrain, u-blox) that subscribe to them. Used by `gps_bringup` for high-accuracy GPS positioning. Part of the GPS/localization subsystem. Maintained by Parker Hannifin Corp (LORD-MicroStrain).

## Nodes

| Node Name | File | Purpose |
|-----------|------|---------|
| `ntrip_client` | `scripts/ntrip_ros.py` | Connects to NTRIP caster, publishes RTCM corrections, optionally subscribes to NMEA for VRS |
| `ntrip_serial_device` | `scripts/ntrip_serial_device_ros.py` | Serial device relay — receives RTCM via ROS topic and forwards to serial port; receives NMEA from serial and publishes to ROS |

## Design Pattern

**Client loop + ROS callbacks:**
- `NTRIPClient` runs in a background thread: connects to caster → receives RTCM chunks → puts in queue
- ROS timer callback drains the queue and publishes RTCM messages
- NMEA subscriber (`/nmea`) → sends GGA sentence to caster (for VRS) via `NTRIPClient.send_nmea()`

**Reconnect logic:** Automatic reconnect on connection loss. `reconnect_attempt_max` (default: 4 attempts) and `reconnect_attempt_wait_seconds` (default: 5s) configurable.

**RTCM message type:** Supports both `mavros_msgs/RTCM` and `rtcm_msgs/Message`. Configured via `rtcm_message_package` param (default: `mavros_msgs`).

**NMEA input modes:** Can receive NMEA as:
1. `nmea_msgs/Sentence` on `/nmea`
2. `sensor_msgs/NavSatFix` on `/fix` (synthesizes GPGGA from lat/lon/alt)

## ROS Interfaces

### Publishers
| Topic | Type | Notes |
|-------|------|-------|
| `rtcm` | `mavros_msgs/RTCM` or `rtcm_msgs/Message` | RTCM correction data for GPS receiver |

### Subscribers
| Topic | Type | Notes |
|-------|------|-------|
| `nmea` | `nmea_msgs/Sentence` | NMEA GGA to send to caster for VRS positioning |
| `fix` | `sensor_msgs/NavSatFix` | Alternative to NMEA — synthesizes GPGGA from fix |

### Parameters

| Param | Default | Description |
|-------|---------|-------------|
| `host` | `127.0.0.1` | NTRIP caster hostname/IP |
| `port` | `2101` | NTRIP caster port |
| `mountpoint` | `mount` | Mountpoint name on the caster |
| `ntrip_version` | `None` | NTRIP version (`None`, `'Ntrip/2.0'`) |
| `authenticate` | `False` | Enable username/password auth |
| `username` | `''` | NTRIP username (if `authenticate=true`) |
| `password` | `''` | NTRIP password (if `authenticate=true`) |
| `ssl` | `False` | Use SSL/TLS connection |
| `cert` | `None` | Client certificate path (SSL) |
| `key` | `None` | Client key path (SSL) |
| `ca_cert` | `None` | CA certificate path (SSL) |
| `rtcm_frame_id` | `odom` | frame_id for published RTCM messages |
| `rtcm_message_package` | `mavros_msgs` | RTCM msg type: `mavros_msgs` or `rtcm_msgs` |
| `nmea_max_length` | 82 | Max NMEA sentence length to accept |
| `nmea_min_length` | 3 | Min NMEA sentence length to accept |
| `reconnect_attempt_max` | 4 | Max reconnect attempts before fatal error |
| `reconnect_attempt_wait_seconds` | 5 | Seconds between reconnect attempts |
| `rtcm_timeout_seconds` | 4.0 | Seconds without RTCM before warning |

## Launch Files

```bash
ros2 launch ntrip_client ntrip_client_launch.py \
  host:=rtk2go.com \
  port:=2101 \
  mountpoint:=MY_MOUNTPOINT \
  authenticate:=True \
  username:=user@email.com \
  password:=password
```

For serial relay:
```bash
ros2 launch ntrip_client ntrip_serial_device_launch.py \
  host:=rtk2go.com mountpoint:=MY_MOUNT \
  device:=/dev/ttyUSB0 baud:=115200
```

## Config Files
`.devcontainer/` — VS Code dev container config only, not runtime.

## Key Dependencies

| Dependency | Usage |
|------------|-------|
| `nmea_msgs` | `Sentence` msg for NMEA input to caster |
| `rtcm_msgs` | `Message` RTCM output (optional, alternative to mavros_msgs) |
| `mavros_msgs` | `RTCM` output (default; may not be available without mavros) |
| `python3-serial` | Serial port interface for `ntrip_serial_device` |

## Build Notes
Standard `ament_python`:
```bash
colcon build --packages-select ntrip_client
```

Requires either `mavros_msgs` or `rtcm_msgs` to be built first. If neither is available, the node will `fatal` on startup.

## Known Issues

| Severity | Description |
|----------|-------------|
| Medium | Default `rtcm_message_package=mavros_msgs` requires `mavros_msgs` to be installed. In non-mavros deployments, must explicitly set `rtcm_message_package:=rtcm_msgs` |
| Low | `rtcm_frame_id` defaults to `odom` — this is an incorrect frame for RTCM messages (they have no physical frame); most GPS drivers ignore this field |
| Info | Upstream community package (LORD-MicroStrain/ntrip_client). Do not fork. |
