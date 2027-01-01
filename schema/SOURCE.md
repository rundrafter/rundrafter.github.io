# Contract source

Vendored from the upstream `rundrafter` repo's intake contract
(`src/rundrafter/validate/`):

- `intake-schema.json`
- `intake-example.json`

Also generated from upstream `config/defaults.yaml` (the keys named in
`scripts/sync_contract.py`'s `_CONSTRAINTS_KEYS`), under the same pin:

- `form-constraints.json`

Pinned upstream revision:

revision: 629e5756b1eebc1186b5651221d84a057d699a9c

Re-sync with `just sync-contract` (`uv run python scripts/sync_contract.py`).

## Cross-field rule parity

The cross-field rules in `assets/assemble.js` mirror upstream
`src/rundrafter/validate/validate.py` (constraints documented in
`docs/spec/contracts.md`). These aren't vendored - only their upstream
revision is pinned, checked by `just check-contract` against the sibling
checkout.

rules_revision: 629e5756b1eebc1186b5651221d84a057d699a9c

After syncing assemble.js (and, if the rule text needs updating, upstream's
docs/webform-architecture.md) to a rule change upstream, run
`uv run python scripts/sync_contract.py --update-rules-revision` (sibling
checkout required) to record the new pin.
