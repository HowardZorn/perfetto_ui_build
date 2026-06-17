# Perfetto UI Build

This repository provides pre-built versions of [Perfetto UI](https://ui.perfetto.dev/) for convenient use within internal networks.

Since the official Perfetto UI is hosted externally, accessing it from an internal network can be difficult. This project repackages the built Perfetto UI assets so that teams working behind a firewall can easily deploy and use the trace viewer locally.

## Download

All build artifacts are available in the [Releases](https://github.com/HowardZorn/perfetto_ui_build/releases) page.

Pick the version you need and download the attached assets. No build steps required — just serve the files with any static file server.

## Quick Start

1. Download the latest build from [Releases](https://github.com/HowardZorn/perfetto_ui_build/releases).
2. Extract the archive.
3. Serve the files with a static HTTP server, for example:

   ```bash
   # Python
   python3 -m http.server 8080

   # Node.js
   npx serve .
   ```

4. Open `http://localhost:8080` in your browser.

## Notes

- These builds are generated from the official [Perfetto](https://github.com/google/perfetto) open-source project.
- No modifications have been made to the original UI functionality.
- For the latest features, visit the official [Perfetto UI](https://ui.perfetto.dev/) or build from source.
