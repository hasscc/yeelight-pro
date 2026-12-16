# 💡 Yeelight Pro for Home Assistant

Home Assistant custom integration for Yeelight Pro gateways and Wi-Fi panels over the local LAN protocol (v2.4, TCP port `65443`, `local_push`).

## Features & Supported Devices

- **Gateways**: Yeelight Pro Gateway and Wi-Fi Panel (全面屏)
- **Lights & Mesh Groups**: On/off, brightness, color temperature (`2700–6500 K`), RGB, zoom/focus angle, transition, and delay-off
- **Switches & Panels**: Double relays, multi-key switch panels (with backlight), rotary knobs, and button/spin events
- **Covers & Dream Curtains**: Position control, stop, target/observed tilt angle (`0–180°`), and read-only calibration status
- **Climate & VRF**: Single-channel air conditioners and multi-channel VRF units
- **Bath Heaters**: Power, heating modes, ventilation/fan/heat levels, target temperature, delay-off, and temperature sensor
- **Sensors**: Motion/presence, approach, illuminance/light level, door/contact & tamper, temperature & humidity, and TOF handwave
- **E-Series Smart Low-Voltage Cabinet**: Light, on/off fan, temperature, and humidity grouped under one physical device
- **Scenes & Events**: Scene trigger buttons, reported scene state sensors, and Home Assistant `yeelight_pro_event` bus events

<a name="installing"></a>
## Installation

#### Method 1: [HACS (**Click to install**)](https://my.home-assistant.io/redirect/hacs_repository/?owner=hasscc&repository=yeelight-pro&category=integration)

#### Method 2: Manually install via Samba / SFTP
> [Download](https://github.com/hasscc/yeelight-pro/archive/main.zip) and copy `custom_components/yeelight_pro` folder to `custom_components` folder in your HomeAssistant config folder

#### Method 3: One-key shell via SSH / Terminal & SSH add-on
```shell
wget -O - https://hacs.vip/get | DOMAIN=yeelight_pro bash -
```

#### Method 4: `shell_command` service
1. Copy this code to `configuration.yaml`:
    ```yaml
    shell_command:
      update_yeelight_pro: |-
        wget -O - https://hacs.vip/get | DOMAIN=yeelight_pro bash -
    ```
2. Restart HA core
3. Call [`service: shell_command.update_yeelight_pro`](https://my.home-assistant.io/redirect/developer_call_service/?service=shell_command.update_yeelight_pro) in Developer Tools
4. Restart HA core again

## Configuration

1. Enable **LAN control** in the Yeelight Pro mobile app first.
2. In Home Assistant, go to **Settings → Devices & Services → Add Integration** and search for **Yeelight Pro**.
3. Enter the gateway IP address and select the device type (`Gateway Pro` or `Wifi Panel`).

## Services

- `yeelight_pro.send_command`: Send a protocol-native LAN command (`method`, `params`, `nodes`, `scenes`) to a configured gateway.
- `yeelight_pro.mock_incoming_message`: Inject a JSON or Python-dict payload into the gateway message handler for testing/debugging.

## Notes

- **Mesh group entity IDs**: Mesh groups (`nt=4`) include the node type in their unique ID (`light.yp4_3_<id>_light`, `number.yp4_3_<id>_delayoff`) to avoid collisions with individual devices (`nt=2`). Individual device entity IDs are unchanged.
- **State updates**: Entity states reflect actual gateway push reports rather than optimistic command ACKs. Disconnecting marks entities unavailable until fresh state is observed after reconnect.
- For protocol details and release history, see [docs/protocol-v2.4.md](docs/protocol-v2.4.md) and [CHANGELOG.md](CHANGELOG.md).
