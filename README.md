# awesome-doit-devkit

EspHub projects and firmware examples for DOIT ESP32 DevKit series.

## Supported Boards

- `doit/esp32-devkit-v1`

## Projects

| Slug | Name | Boards |
| --- | --- | --- |
| `blink` | DOIT ESP32 DevKit V1 Blink | `doit/esp32-devkit-v1` |

## Return to EspHub Bootloader

For an in-app **Return to EspHub Bootloader** action, include `eh_agent.h` and call `eh_enter_bootloader()` after `eh_agent_start()` succeeds. The device restarts on success. If the call returns an error, report it in the application.
