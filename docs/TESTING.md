# Testing status

Local software checks and live Home Assistant/Crestron verification are
separate evidence. Passing a local check does not prove end-to-end behavior.

## Current evidence

- **Focused local checks:** `python tools/test_xsig_hub_protocol.py` runs seven
  asyncio protocol tests without Home Assistant, including rejection of a peer
  whose source IP differs from the configured processor. The
  `python tools/check_flows.py` command checks form-schema serialization,
  processor-IP validation, and selected entity-category, RGB, climate
  unit-selector, and media-player mute-mode behavior using Home Assistant
  stubs. Both commands pass locally; the flow check includes Add/Edit
  persistence and validation for
  these selectors. The flow check also verifies optional-zero clearing for
  light, cover and climate joins, divisors, climate step and number ranges. It
  checks climate native-temperature readings, setpoints and C/F conversions.
  A simulated-Core 2026.10 check covers the legacy climate properties and unit
  conversions required by the declared minimum version. These checks use
  Home Assistant stubs and are targeted, not comprehensive.
- **Optional-field zero regression:** Core 2026.12.2's real edit schema accepts
  zero from blank optional join fields; the integration normalizes these to
  empty before range validation and removes them when saving. Required join zero
  remains invalid. Local flow tests also cover optional divisors and range steps.
- **Climate runtime API smoke test:** on 2026-12-18, Core 2026.11.3's real
  climate state generation and set-temperature handler with a simulated hub
  verified state and command conversions in both °C/°F directions, for single
  and range setpoints. The registered `reload_connection` service rejected a
  simulated non-admin call. The climate conversion check is numeric and uses
  simulated joins; physical thermostat testing is not needed for this API change.
- **Home Assistant version matrix (local):** the ignored Compose file runs the
  latest stable Core (`stable`, currently 2026.12.2) at port 8123 and the
  declared minimum Core 2026.10.0 at port 8124 with an isolated fresh config.
  Run `docker compose pull homeassistant` before starting the latest service to
  refresh the mutable `stable` tag; start the minimum profile with
  `docker compose --profile ha-minimum up -d homeassistant-minimum`. The two
  instances use separate config directories. `check_config` passes on both.
  Direct tests on 2026.12.2 cover climate state and service conversion in both
  unit directions, entity/options-flow imports and the registered admin-only
  reload service. Core 2026.10.0 passes the legacy climate-property and unit
  conversion smoke test. On 2026-12-19, the maintainer confirmed setup,
  entity duplication, Overview, processor reconfiguration and climate UI on
  the minimum-version instance. The climate kept the default name **New**;
  listener logs showed reloads with no setup errors. The entity is unavailable
  while the test proxy is off, as expected. On 2026-12-19, a manually started
  Windows host proxy allowlisted
  the Crestron test client and forwarded TCP to each isolated container, one at
  a time. Both Core versions logged repeated digital, analog and serial join
  traffic; the analog counter advanced, the digital state alternated, and the
  serial payload matched the bench program. The maintainer then mapped analog,
  digital and serial test entities on both cores; Recorder states confirmed the
  analog counter, alternating binary state and serial text updating. HA sees
  the Docker proxy/gateway as its peer; this proxy route does not verify the
  integration's direct source-IP check, which is enforced by the host proxy for
  this test. Temporary one-shot automations in the ignored test configs invoked
  the previously missing HA output tests. On Core 2026.12.2, digital and serial
  echoes were confirmed; the analog echo had already passed in the previous
  run. On Core 2026.10.0, digital, analog and serial echoes are all confirmed.
  The temporary automations were removed after the test. Home Assistant warned
  that the local analog test sensors had device classes without required units;
  the test entities should use no device class or a matching unit.
- **Options-flow UI check:** on 2026-12-19, the maintainer confirmed on Core
  2026.12.2 that processor reconfiguration and options reload work; Overview's
  **OK** button returns to Configure; and duplicating an entity keeps its
  settings/joins while adding the `copy` suffix. The maintainer also reports
  completing zero-versus-blank UI checks for climate, number and light fields
  on both Core versions. Setting an optional join to zero submits without a
  validation error and is shown as cleared when reopened. These UI results are
  maintainer-reported, not independently observed.
- **Automation/Marketplace catalog:** `.github/workflows/ci.yaml` runs Ruff,
  the local protocol/config-flow checks, hassfest and the HACS catalog
  validation action on push and pull request. Home Assistant 2026.11 replaced
  the HACS custom integration with the built-in Marketplace; the Marketplace
  continues to use the HACS catalog, `hacs.json`, and validator. Ruff and the
  two local checks passed, as did hassfest and the catalog action on the
  Marketplace layout and its merge to main. On Home Assistant Container
  2026.11.3, the maintainer confirmed installation from a custom repository
  link and operation on the production system. A local installation also
  succeeded; an existing unloaded entry required a restart before it listened.
  On 2026-12-19, the official `homeassistant.reload_config_entry` action was
  tested on already-loaded entries in both local Core versions: the XSIG
  listener stopped and restarted while the Core containers stayed up. Core's
  `ConfigEntries.async_reload` implementation also calls setup when an entry
  is not loaded. The maintainer reports that the action recovered an unloaded
  Marketplace-installed entry without a Core restart; this last result is
  user-reported and was not independently observed.
  Marketplace updates remain unverified. The local checks do not validate
  behavior in a running Home Assistant. On 2026-11-28, the maintainer reported
  testing `0.5.1-beta.1` on the definitive Home Assistant installation, with an
  overall positive result. This is maintainer-reported and not independently
  observed; individual scenarios were not itemized, so rejection of a
  deliberately unauthorized peer is not claimed as a separately verified
  case. Earlier Windows Docker Desktop testing used a test-only host TCP proxy
  that filtered the Crestron source IP before forwarding to the container;
  because Docker Desktop rewrites the socket peer address, that setup did not
  prove direct source-IP matching inside HA.
- **Hardware:** Home Assistant Container (Core 2026.10.4, Frontend 20260930.5)
  with a Crestron DIN-AP3 running firmware 1.8001.5761.28479. On 2026-11-10,
  the maintainer reported successful tests of digital, analog and serial joins,
  TCP connection/disconnection, and additional single-byte cases (the exact
  bytes/commands were not specified). This is a maintainer-reported result;
  it has not been independently observed. Record protocol cases more precisely
  if further testing is done.
- **Legacy YAML import:** the maintainer reports that it worked in an earlier
  test, but it was not retested during the 2026-11-10 hardware session. The
  earlier report does not specify whether it covered only importing the file
  or also live synchronization of the imported rules with the Crestron
  processor; that synchronization therefore remains unverified. The import
  form uses a multiline text field; paste the complete `crestron.yaml`
  contents with their original line breaks and indentation (open the file in a
  text editor and copy it; direct file upload is not supported). The automated
  flow check verifies form serialization, but does not independently test YAML
  parsing or imported-rule correctness.

## Manual UI checks

On 2026-12-19, the maintainer reported completing processor reconfiguration,
climate entity creation, and blank-versus-zero checks for climate, number and
light on both Core versions. Optional join zero is cleared after saving and
reopening; valid numeric zero values remain. The minimum climate used the
Home Assistant default name **New**. A climate showing unavailable with the
proxy off is expected. These UI results are maintainer-reported, not
independently observed.

The maintainer also reports that **Reload config entry** recovered an unloaded
Marketplace-installed entry without restarting Core. This is user-reported;
updates to integration code still require a Core restart.

## Before a release

Record the Home Assistant version, processor/model/firmware, and results.
Run software checks and hardware checks separately, and report which were
actually completed rather than marking an entire category as tested.

## Development workflow

Reloading a config entry reloads integration data but does not re-import
Python modules. Restart Home Assistant Core after code changes. Debug logging
can be enabled with:

```yaml
action: logger.set_level
data:
  custom_components.crestron_xsig: debug
```

Reset the level to `info` when finished. Logs can help diagnose protocol
traffic, but are not a substitute for an observed Home Assistant result or a
hardware check.
