# awesome-doit-devkit

EspHub projects and firmware examples for DOIT ESP32 DevKit series.

## On EspHub

[EspHub](https://esphub.ai) gives coding agents such as Claude Code, Codex, and Cursor MCP tools to build, wirelessly OTA-flash, roll back, and remotely access ESP32 boards.

- **Board pages:** [DOIT ESP32 DevKit V1](https://esphub.ai/boards/doit/esp32-devkit-v1)
- **Browse:** [All ESP32 boards](https://esphub.ai/boards) · [All projects](https://esphub.ai/projects)

## Supported Boards

- `doit/esp32-devkit-v1`

## Projects

| Slug | Name | Boards |
| --- | --- | --- |

## Return to EspHub Bootloader

For an in-app **Return to EspHub Bootloader** action, include `eh_agent.h` and call `eh_enter_bootloader()` after `eh_agent_start()` succeeds. The device restarts on success. If the call returns an error, report it in the application.
