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
  these selectors. They are targeted checks, not a comprehensive integration
  suite.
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
