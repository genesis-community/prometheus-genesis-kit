<!--- Release Notes for v4.0.0 -- Do not move --->
## Prometheus kit 4.0.0

This release adds an opt-in resolute feature, makes the `monitor-*` features work, and reads PVE network and storage settings from the OCFP vault config. It also fixes the BOSH exodus path for environments whose `genesis.bosh_env` uses the `name@/mount/` form. It supersedes v3.0.1, whose release commit was never part of the kit's development history.

### Breaking changes

Two changes can alter what an existing environment deploys, and one needs an action on your side.

On PVE, the cloud config used to fall back to the bridge `lvnet001` and the storage `zfs-1` when the environment file didn't set them. The kit now resolves each setting from `bosh-configs.cpi.pve_network_bridge` and `bosh-configs.cpi.pve_disk_storage` in the environment file first, then from the OCFP vault config under `cpi/pve`, which `ocfp vault populate` writes, and only then from the defaults `vmbr0` and `local-lvm`. If your environment relied on the old defaults, set both values in the environment file before you redeploy, or the cloud config will point at a bridge and a datastore that may not exist on your cluster.

The blueprint now accepts every feature that starts with `monitor-`, such as `monitor-credhub`. Before this change, the kit rejected such a feature as invalid unless the environment supplied an ops file with the same name, so the environment failed to render. Now the feature's manifest joins the deployment, and its jobs and exporters arrive at your next deploy. A `monitor-` feature the kit doesn't know still fails with a message saying it isn't valid.

### Genesis minimum

This kit needs Genesis 3.1.0 or later, the same as 3.0.1.

### BOSH releases the kit pins

By default the kit pins these releases.

- prometheus 31.3.1
- bpm 1.4.30
- postgres 54.0.0
- bosh-dns-aliases 0.0.4

The `resolute` feature pins bpm 1.4.41 and postgres 57.0.0 with PostgreSQL 16, because older bpm releases bundle a tini that doesn't compile on resolute.

### Features

The opt-in `resolute` feature sets the stemcell OS to ubuntu-resolute. It refuses an environment that sets a different `params.stemcell_os`, and it refuses ubuntu-resolute without the feature. The default stemcell stays ubuntu-noble, and the node-exporter runtime config now includes ubuntu-resolute. If you move an existing deployment from noble to resolute with its data kept, MANUAL.md describes the one-time postgres collation refresh.

The PVE bridge and disk storage now come from the OCFP vault config, as described under breaking changes.

### Fixes

When `genesis.bosh_env` used the `name@/mount/` form that ocfp renders, the kit pasted the value into the director's exodus path, so the Vault read went to a path that didn't exist and found nothing. The kit now reads the `BOSH_ALIAS` value that Genesis exports, and it keeps the older `genesis.bosh_env`, `params.bosh`, `genesis.env`, and `params.env` fallbacks for create-env and older Genesis versions.

The `monitor-cf` exporters read `meta.skip_ssl_validation`, which the kit defines, instead of a key that nothing defined, so the merge no longer fails when `monitor-cf` is on.

The hooks resolve the Genesis library fallback path correctly. The old path had a stray dot and never resolved.
