# Zabbix ACPs adaptation — official-source fork

This repository is a **GitHub fork of [zabbix/zabbix](https://github.com/zabbix/zabbix)**.
It is the official Zabbix code base (monitoring server, UI, API, agents and
documentation) with a self-developed adaptation for the **ACPs protocol family**
added under [`acps/`](acps/).

- **Fork parent:** `zabbix/zabbix` — GitHub records the fork relationship.
- **Fork base commit:** `5e24c5c12442a29eeedc7e09259284b983e87a5b` (upstream `master` at fork time).
- **Standalone connector project:** [Ruiyi-Zhang-BUPT/zhangruiyi-felix-acps-connector-zabbix](https://github.com/Ruiyi-Zhang-BUPT/zhangruiyi-felix-acps-connector-zabbix).
- **ACPs reference:** [AIP-PUB/ACPs-community](https://github.com/AIP-PUB/ACPs-community) (ACPs v2.x specification family).

This is not an official Zabbix release and is not endorsed by Zabbix SIA.
For Zabbix support, security advisories and source of truth, use the upstream
repository. All upstream code, notices and licence files are preserved here.

## What is added in this fork

The ACPs adaptation is self-developed and isolated under [`acps/`](acps/):

- `acps/acps-connector.json` — ACPs-R connector manifest (`connector_id:
  zabbix.acps`, schema `acps-r-connector/v0.2`) with 32 capabilities.
- `acps/src/zabbix_acps/` — governed connector core (5,000+ lines including
  tests and wiki): 4A, RBAC, hash-chained audit, Zabbix JSON-RPC client,
  pinned 232-method Zabbix 8.0 API catalog, curated read/action capabilities
  and bundled user/tech wiki.
- `acps/docs/`, `acps/tests/`, `acps/patches/` — specification, ADRs, tickets,
  live Zabbix 8.0.1 acceptance evidence and the acps-refactored runtime
  allowlist patch.

The adapter is **ACPs-native only; there is no MCP bridge, MCP server, MCP
dependency or MCP listener**. Version 0.1.0 had an optional MCP compatibility
experiment; it was removed in 0.2.0 on the project owner's direction. Only its
historical evidence is archived under `acps/docs/archive/mcp-bridge-v0.1.0/`.
See `acps/docs/adr/0005-acps-only-remove-mcp.md`.

### ACPs adaptation scope

- **32 capabilities**: 19 monitoring reads (hosts, groups, items, history,
  trends, triggers, problems, events, alerts, templates, maintenance, maps,
  graphs, dashboards, proxies, services, SLAs, users, audit log), 4 typed
  actions (event acknowledgement, maintenance create/update/delete), and 9
  governance/API/wiki capabilities.
- **232 Zabbix 8.0 API methods** (including `apiinfo.version`) covered through
  a permission-classified, pinned pass-through; unknown and authentication
  control methods are refused before any provider call.
- **4A + RBAC**: account registry, loopback/bearer authentication, four roles
  (viewer, responder, operator, administrator), audit chain verification.
- **Technical wiki and user wiki**, searchable via two capabilities.
- **Live-validated** against Zabbix 8.0.1 on the Kali Lab Kubernetes deployment
  (see `acps/docs/evidence/live/`).

## Using the adaptation

The ACPs-R runtime loads the connector manifest through `ACPS_CONNECTOR_SPECS`.
The supplied patch adds the new connector id to the runtime allowlist (the
reference runtime hard-codes the original 15 connector ids).

```bash
git clone https://github.com/Ruiyi-Zhang-BUPT/zabbix.git
cd zabbix/acps
uv venv --python 3.12 .venv
uv pip install --python .venv/bin/python -e ".[test]"
# Configure ZABBIX_API_URL and ZABBIX_API_TOKEN (or username/password) in a
# 0600 env file, then apply acps/patches/acps-refactored-add-zabbix-connector.patch
# to an acps-refactored checkout and start its native runtime.
```

See `acps/README.md` for configuration, the full capability/role tables, CLI
commands and tests.

## Provenance and licence

- Upstream Zabbix is licensed **AGPL-3.0** (see the repository's `COPYING`);
  upstream copyright and notices remain in place.
- The ACPs adaptation in `acps/` was developed for this fork by Ruiyi Zhang
  and is distributed in this fork under AGPL-3.0-compatible terms as part of the
  combined work. The standalone connector repository also carries an Apache-2.0
  licence for its original code.
- Only additions (`ACPS_FORK.md`, this README note, `acps/`) were made on top
  of the upstream tree at the fork-base commit above. The Zabbix core remains
  upstream code and is not rewritten by this adaptation.
