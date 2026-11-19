# Always Active Browser Session Keep-Alive

A browser activity simulation utility and policy management suite that prevents idle timeouts, screensaver locks, and inactivity triggers across web applications and enterprise portals.

## Components

- Chrome Extension: Manifest V3 background worker and content injector that periodically dispatches synthetic interaction signals to maintain active session headers.
- System Policy Scripts:
  - `install_policy.bat`: Configures administrative registry entries for enterprise policy installation.
  - `install_hidden.ps1`: Background scheduled deployment script for automated headless execution.
  - `remove_policy.ps1`: Administrative cleanup and policy reset utility.

## Installation

### Manual Extension Load

1. Open Chrome and navigate to `chrome://extensions/`.
2. Turn on "Developer mode".
3. Click "Load unpacked" and select the extension directory.

### Enterprise Policy Installation

Run `install_policy.bat` from an elevated administrative command prompt.
