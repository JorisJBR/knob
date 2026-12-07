# Knob: ESPHome Home Assistant Display

Knob is a Home Assistant display built with ESPHome and LVGL for an Elecrow 2.1-inch, 480 x 480 circular screen. It uses an ESP32-S3 and has a rotary encoder, push button, and touchscreen.

## Navigation and Controls

- Double-press the encoder button to open the page menu. Turn the encoder to browse pages and single-press to open the selected page.
- On pages, the encoder performs the page's main action, such as scrolling a list, changing volume or brightness, or adjusting a setpoint.
- Single-press actions depend on the page: toggle a light, play or pause music, start or pause the timer, cycle forecast type or climate mode, complete a to-do item, or confirm an alarm action.
- Long-press on Music opens the source selector. Turn the encoder to choose a source and press to confirm.
- Touch controls are available for page-specific actions where shown, including Music transport controls and alarm PIN entry.

## Pages

- **Clock:** Shows the current time and date. The encoder sets a timer from 0 to 60 minutes; press to start, pause, or resume it. A completed timer flashes until acknowledged.
- **Light:** Shows the light state and brightness. Turn the encoder to adjust brightness and press to toggle the light.
- **Climate:** Shows the climate setpoint and mode. Turn the encoder to adjust the target temperature and press to cycle through supported HVAC modes.
- **Music:** Shows media-player state and track information. Turn the encoder to adjust volume; press to play or pause. Previous/next controls are available on screen.
- **Weather:** Shows hourly or daily forecasts. Press to switch forecast type and turn the encoder to scroll through forecast entries.
- **To-do:** Lists items with completion state and due dates. Turn the encoder to select an item and press to mark it complete or reopen it. Overdue reminders are checked periodically and respect the configured sleep window.
- **Calendar:** Shows events in the next 24 hours from the configured calendars. Turn the encoder to scroll. Each event displays its source calendar and a color from the configured palette.
- **Alarm:** Turn the encoder to select an available arm/disarm action and press to confirm. PIN entry is shown when the alarm integration requires a code.
- **Camera:** Displays refreshed camera snapshots.
- **Energy:** Shows current energy price and power usage, with color-coded indicators.

## Notifications and Display

Home Assistant can send text through the **Notification Text** entity; non-empty text opens a full-screen notification. The display dims after inactivity and follows the configured sleep behavior.

## Configuration

Set entity IDs and display options in `knob.yaml`; Wi-Fi and API credentials belong in `secrets.yaml` (see `secrets.example.yaml`). `calendar_entities` is the comma-separated list of calendars to query. `calendar_colors` is a comma-separated list of six-digit hex colors in the same order as `calendar_entities`.

