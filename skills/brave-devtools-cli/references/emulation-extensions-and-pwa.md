# Emulation, Extensions, PWA & Experimental Reference

Commands for device/network emulation, Brave extensions, Progressive Web Apps, and experimental tool categories.

## Emulation

Each `emulate` call replaces all previously configured emulation settings (except `--extraHttpHeaders`), so pass all desired settings in a single call.

```bash
brave-devtools emulate 1 --networkConditions "Offline" # Emulate network conditions (resets other settings)
brave-devtools emulate 1 --cpuThrottlingRate 4 --geolocation "0,0" # Emulate CPU throttling and geolocation (resets other settings)
brave-devtools emulate 1 --colorScheme "dark" --viewport "1920x1080" # Emulate color scheme and viewport (resets other settings)
brave-devtools emulate 1 --userAgent "Mozilla/5.0..." # Emulate user agent (resets other settings)
brave-devtools resize_page 1 1920 1080 # Resizes the selected page's window
```

## Extensions

```bash
brave-devtools list_extensions # Lists the unpacked Brave extensions loaded in the browser
brave-devtools install_extension "/path/to/extension" # Installs a Brave extension from the given path
brave-devtools uninstall_extension "extension_id" # Uninstalls a Brave extension by its ID
brave-devtools reload_extension "extension_id" # Reloads an unpacked Brave extension by its ID
brave-devtools trigger_extension_action "extension_id" # Triggers the default action of an extension by its ID
```

## Progressive Web Apps (requires `--categoryPwa=true`)

```bash
brave-devtools install_pwa "https://example.com/" "https://example.com/" # Install PWA by manifest ID and install URL
brave-devtools launch_pwa "https://example.com/" # Launch installed PWA
brave-devtools get_os_app_state "https://example.com/" # Get OS app installation state
brave-devtools uninstall_pwa "https://example.com/" # Uninstall PWA and close windows
```

## Experimental Features

`click_at` requires starting the daemon with `--experimentalVision=true`. WebMCP and third-party developer tools are enabled by default in the CLI (WebMCP still requires Brave 150+ with `--enable-features=WebMCP`).

```bash
brave-devtools click_at 1 100 200 # Clicks at the provided coordinates on page 1 (requires --experimentalVision=true on start)
brave-devtools list_webmcp_tools 1 # List all WebMCP tools on page 1
brave-devtools execute_webmcp_tool 1 "tool_name" --input '{"arg":"val"}' # Execute a WebMCP tool on page 1
brave-devtools list_3p_developer_tools 1 # List third-party developer tools on page 1
brave-devtools execute_3p_developer_tool 1 "tool_name" --params '{"arg":"val"}' # Execute third-party developer tool on page 1
```
