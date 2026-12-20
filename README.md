# Crestron XSIG for Home Assistant

A custom Home Assistant integration that connects to a Crestron control
system over XSIG. Home Assistant listens as a TCP server; the Crestron
processor connects as a client. The integration supports digital,
analog and serial joins, entity configuration from the Home Assistant
UI, and bridges between existing Home Assistant entities and Crestron.

## At a glance

This SIMPL example shows the Crestron TCP/IP client connecting to Home
Assistant and an XSIG symbol carrying temperature, dimmer and switch signals
in both directions:

![Crestron SIMPL example showing the TCP/IP client and XSIG signals connected to Home Assistant](docs/images/homepage%20example.png)

Minimum supported Home Assistant Core version: **2026.10.0**.

## Installation and setup

### Home Assistant 2026.11 and newer: Marketplace

[![Open Crestron XSIG in the Home Assistant Marketplace](https://my.home-assistant.io/badges/marketplace_repository.svg)](https://my.home-assistant.io/redirect/marketplace_repository/?owner=morettigiorgio&repository=ha-crestron-xsig&category=integration)

Open **Settings → Marketplace** and add this GitHub repository if it is not
yet available in the catalog. Install **Crestron XSIG**, then continue with
**Add Integration** below. Installation from a custom repository link has been
tested. On 2026-12-20 the maintainer reports updating to `0.6.0-beta.1` through
the Marketplace and confirming the integration worked on the definitive Home
Assistant system. This result is user-reported, not independently observed.

If a Crestron XSIG config entry exists but remains unloaded after installation,
try **Settings → Developer Tools → Actions → Home Assistant Core Integration:
Reload config entry**, select that entry, and run the action. It reloads just
that entry without restarting Home Assistant, requires administrator rights,
and Core also sets up an entry that is currently not loaded. See the
[official action documentation](https://www.home-assistant.io/actions/homeassistant.reload_config_entry/).
On 2026-12-19, the maintainer reported using this action to recover an
unloaded Marketplace-installed entry without restarting Core. Do not use this
instead of a Home Assistant restart after a Marketplace code update;
[Marketplace updates currently require one](https://www.home-assistant.io/blog/2026/11/04/release-202611/).

### Older Home Assistant versions

Before Home Assistant 2026.11, install the repository through HACS as a custom
repository with category **Integration**. Alternatively, for a manual install,
copy `custom_components/crestron_xsig/` from this repository into
`<config>/custom_components/crestron_xsig/`; `manifest.json` must be directly
inside that directory. Restart Home Assistant after a manual install.

### Set up the integration

1. Open **Settings → Devices & Services → Add Integration**, search for
   **Crestron XSIG**, and enter the processor's IPv4 address and the TCP port
   Home Assistant will listen on. Optionally give the processor a friendly
   name; it appears in Home Assistant and identifies that hub in its overview.
2. Configure the Crestron TCP/IP client to connect to Home Assistant's own
   IP address on that port. Connect the client to an XSIG (Intersystem
   Communication) symbol and wire the signals to the appropriate joins.

The **processor IPv4 address** is the source address the Crestron uses when it
connects to Home Assistant; it is not Home Assistant's destination address.
The listener binds to all Home Assistant interfaces internally, so do not
enter `0.0.0.0` as the processor address. Home Assistant accepts XSIG traffic
only from the configured processor IP and closes connections from other peers
before processing any data. This prevents other network devices from receiving
exposed states, triggering configured actions, or injecting join events.

Each processor needs its own integration entry, processor IP address, and
unique listener port. The listener binds to all Home Assistant interfaces, so
its port must be unique even when two processors have different IP addresses.
Give each entry a distinct friendly name to recognize it in Home Assistant;
the join overview is scoped to that one entry. Existing
entries created before this restriction must be opened with **Reconfigure**
and given the processor's IPv4 address before they can connect. If Docker, NAT,
or another TCP proxy rewrites the source address,
Home Assistant may see the gateway/proxy IP instead of the Crestron IP; use a
network path that preserves the processor's source address rather than allowing
a shared gateway address.

## Configuration and features

Use **Settings → Devices & Services → Crestron XSIG → Configure** to
add, edit or remove entities and rules. Supported entities include
switches, brightness/RGB lights, covers, sensors, binary sensors, climate,
media players, text (serial output), numbers (analog output) and buttons
(digital pulse output). Entities can be organized on the integration's
processor device, custom child devices, or other Home Assistant devices.

The Configure menu also supports:

- **Overview of configured joins:** inspect the sorted inventory for the
  selected processor only—not all configured hubs. It identifies the config
  entry by its Home Assistant name and processor IP/port; **OK** returns to the
  Configure menu. For a downloadable
  JSON snapshot, use **Download diagnostics** in the integration entry menu;
  review the file before sharing because it contains configured templates and
  scripts.
- **Expose (Home Assistant → Crestron):** send an existing entity's
  state or a template result to a typed XSIG join (`dN`, `aN` or `sN`).
- **Action (Crestron → Home Assistant):** run a Home Assistant action
  sequence when a configured join is received; the action can use
  `{{ value }}`.
- **Duplicate an entity:** create a copy with the same settings and joins, a
  fresh entity identity, and ` copy` appended to its name. Edit the copy to
  change its joins or settings as needed.
- **Import legacy YAML:** imports `to_joins` and `from_joins` from an older
  `crestron.yaml` as exposes and actions. The import flow has been tested
  successfully. Paste the complete file contents into the multiline field,
  preserving line breaks and indentation (open the file in a text editor and
  copy it); direct file upload is not supported. Crestron synchronization
  should still be verified separately on your system.

Changes made in the Configure menu reload the integration automatically.
The allowed processor IP address and listener port can be changed through the
integration's reconfigure flow.

Each Add/Edit form links to a type-specific guide with every available option,
join direction, wiring advice, and Home Assistant/SIMPL examples. Start at
[docs/help/README.md](docs/help/README.md) for the complete guide index.

## Services

| Service | Description |
|---|---|
| `crestron_xsig.set_digital` | Write a digital join (1–4096); select `entry_id` when multiple processors are configured. |
| `crestron_xsig.set_analog` | Write an analog join (1–1024), value 0–65535; select `entry_id` when multiple processors are configured. |
| `crestron_xsig.set_serial` | Write a serial join (1–1024), up to 252 encoded bytes; select `entry_id` when multiple processors are configured. |
| `crestron_xsig.reload_connection` | **Administrators only.** Briefly reload the selected config entry, or all entries if no entry is selected; the Crestron processor must reconnect. |

Digital, analog and serial joins have separate number ranges. Refer to
the wiring guide for signal direction and entity-specific scaling.

## Behavior and limitations to know

- Media-player Add/Edit lets you select a momentary **toggle pulse** (the
  default, for Crestron programs that toggle mute) or **set requested state**
  (explicit muted/unmuted ON/OFF).
- Climate Add/Edit lets you set the processor temperature unit to **Home
  Assistant**, **Celsius**, or **Fahrenheit**. Choose the unit actually used by
  the Crestron program. The integration converts climate readings and setpoint
  commands between the processor unit and Home Assistant's system unit.
  Configured minimum/maximum temperatures and step are entered in Home
  Assistant's current temperature unit/scale.
- Multiple configured entries (each with its own listener) are supported;
  multiple Crestron clients on one listener are not. Use one client per
  listener.
- **Recommended after a Crestron/XSIG reboot:** have the Crestron program
  send `0xFC` followed by `0xFD` after reconnecting. `0xFC` clears HA's cached
  digital, analog and serial join values; `0xFD` then refreshes non-zero values
  and re-pushes configured HA exposes. This handles joins that reset to zero
  but are omitted from the processor's status dump, preventing stale HA states.
  Do not send `0xFC` for a normal network interruption if the processor did not
  reset: it intentionally clears HA's cached join state. Details are in the
  [wiring guide](docs/WIRING.md#reconnect-and-full-state-sync).
- Serial values are limited to 252 bytes and use Latin-1 encoding;
  characters outside that encoding are replaced.
- A failed TCP port bind is reported in the Home Assistant log; no
  dedicated repair notification is currently provided.

For the current testing status and known limitations, see
[docs/TESTING.md](docs/TESTING.md) and
[docs/KNOWN_ISSUES.md](docs/KNOWN_ISSUES.md).

## Feedback and contributions

Suggestions, bug reports and contributions are welcome. Please open an
[issue](https://github.com/morettigiorgio/ha-crestron-xsig/issues) for general
feedback and see [CONTRIBUTING.md](CONTRIBUTING.md) before submitting a pull
request. For security concerns, follow [SECURITY.md](SECURITY.md) and report
privately; do not post processor credentials or personal configuration data.

## License and attribution

This project is licensed under the Apache License 2.0; see [LICENSE](LICENSE).
It continues the work of Nick Pope and Georges Khalil, whose contributions are
gratefully acknowledged. See [docs/TRANSPARENCY.md](docs/TRANSPARENCY.md) for
upstream attribution and project history.

This repository is maintained by Giorgio Moretti and has been developed with
substantial assistance from an AI coding assistant. Giorgio reviews and is
responsible for the changes published here.

## Support
If you like my work and want to support me, you can buy me a coffee!

[![ko-fi](https://ko-fi.com/img/githubbutton_sm.svg)](https://ko-fi.com/K3K21T8I02)
