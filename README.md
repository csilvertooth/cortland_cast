# Cortland Cast for Home Assistant

Control Apple Music on a Mac from Home Assistant. This repository distributes the Home Assistant integration. It connects to an existing Cortland Cast server on your Mac.

**Before installing**, make sure you already have a compatible server. The macOS server, its source code and Mac installation packages are no longer distributed here. The automatic ZIP and tar.gz links on the releases page contain the integration, not a Mac installer.

## Install with HACS

1. Open HACS in Home Assistant. In the menu, select **Custom repositories**.
2. Add `https://github.com/csilvertooth/cortland_cast` as an **Integration**.
3. Install **Cortland Cast** and restart Home Assistant.
4. Open **Settings → Devices & services → Add integration** and select **Cortland Cast**.
5. Enter the hostname and port configured for your own server.

For a manual installation, copy the `custom_components/cortland_cast` folder into the `custom_components` directory of your Home Assistant configuration. Restart Home Assistant and follow steps 4 and 5.

## Upgrading from an earlier copy

The public Git history and tags were replaced to remove private material. For a manual Git checkout, use a fresh clone. If HACS has cached an earlier archive of the same version, redownload the integration and restart Home Assistant. Keep your own configuration separate from the downloaded files.

## Support and license

For [integration issues](https://github.com/csilvertooth/cortland_cast/issues), include the integration version and steps to reproduce the problem. Remove names, addresses, access tokens and device details from any logs or screenshots.

See [LICENSE](LICENSE) for the terms that apply to this version.
