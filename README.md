# Price Ring

An electricity price clock: a Wemos D1 mini (ESP8266) with a 16-LED WS2812 ring that shows the
next 16 hours of Nord Pool spot prices (SE3), coloured from green (cheap) to red (expensive).

- **Top LED = now** (pulses). The next 15 LEDs going clockwise are the coming hours.
- Colours are relative to the 16-hour window: green = cheapest, yellow = middle, red = most expensive.
  A minimum spread of 30 öre/kWh keeps a flat day from looking dramatic.
- Dark LED = price not published yet (tomorrow's prices arrive around 13:00).
- Dim blue spinner = no data from Home Assistant.

Home Assistant does the price maths. The ESP only gets a 16-character string such as
`6789987653011000` and turns it into colours.

## Wiring

| Ring | D1 mini |
|------|---------|
| DIN  | D4 (GPIO2) |
| 5V   | 5V |
| GND  | G  |

D4 is driven by the ESP8266's hardware UART1, so the timing is stable and USB serial logging still works.
D4 is also the D1 mini's onboard blue LED, so that LED may flicker along with the data; that's harmless.
If the ring flickers, shorten the data wire or add a level shifter (74AHCT125) or a diode in series
on the ring's 5 V supply.

## Setup

### 1. Home Assistant
1. You need the HACS **nordpool** integration (`sensor.nordpool_kwh_se3_sek_3_10_025`).
   If your sensor has another name, change `src` in the package.
2. Enable packages in `configuration.yaml` if you haven't already:
   ```yaml
   homeassistant:
     packages: !include_dir_named packages
   ```
3. Copy `homeassistant/packages/price_ring.yaml` to `/config/packages/` and restart HA.
4. Check that `sensor.price_ring_levels` shows a 16-character string.

### 2. ESPHome
1. Copy `esphome/price-ring.yaml` into your ESPHome config folder.
2. Add the keys from `secrets.yaml.example` to your `secrets.yaml`.
3. Flash it over USB the first time, then OTA.
4. Adopt the device in HA (**Settings → Devices → ESPHome**). On the device page, turn on
   **"Allow the device to perform Home Assistant actions"**. The text sensor import works without it.
5. If "now" isn't at the top, change `led_offset` (0–15). Use `clockwise: "false"` to flip the direction.

The light entity "Price Ring Ring" lets you set brightness and turn the clock off at night.
If you pick another effect, re-select **Price clock** to get the clock back.

## Ideas
- Fixed thresholds in öre/kWh instead of relative colours (so a cheap day looks all green).
- Dim automatically at night with an HA automation.
- Use 15-minute resolution: 16 LEDs = the next 4 hours.
