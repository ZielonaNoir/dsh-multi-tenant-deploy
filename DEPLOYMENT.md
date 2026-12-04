# DSH multi-tenant deployment

This source snapshot extends [GuoMonth/dsh-multi-tenant](https://github.com/GuoMonth/dsh-multi-tenant) at commit `8ab729924db0f9a0aadaf7f735d27b24e028e905`. The upstream MIT license applies.

Use the [installation guide](docs/en/installation.md) for the OIDC client, HTTPS ingress, wildcard DNS and persistent storage. Provision the deployment's inputs outside the checkout. For a private acceptance environment, use the [upstream Dex and browser fixtures](integration/e2e/README.md) on a dedicated test cluster.

The upstream `v0.12.0-rc.2` package uses the chart embedded in that release and pairs with the `v0.5.0-rc.3` workload image. Its workload contains DSH `0.2.2-rc.3`. The source in this repository uses a newer platform configuration contract. Build it with its bundled chart and connector. Keep the release image and release chart paired when running the upstream baseline.

## Lifecycle changes

- **Enter / create** resumes a verified stopped environment on its original storage. The existing binding journal and operation guard prevent concurrent or uncertain mutations from starting a replacement.
- The optional runtime idle hook is checked every minute with a 30-minute threshold. A runtime must verify the exact environment identity and idle duration, and hold its workload admission guard until stop or cancellation. Running Agent turns, tools, terminals and background work must make the probe return false. An unavailable signal also returns false.
- The upstream Kubernetes connector does not implement the idle hook. Automatic stopping is disabled with that connector. Use the existing Stop / Start controls until the runtime integration can demonstrate complete, race-safe activity accounting.

## Upgrade and recovery

Run the new DSH version on a separate port with an isolated copy of its state. Verify the authentication bundle and any other required plugins against the target version before changing the live unit. Keep the previous unit, configuration and a private data backup. If login or session access fails, restore the previous unit and restore the data backup if the upgrade migrated it.

For tenant environments follow the [operations guide](docs/en/operations.md). Use Stop to release compute while preserving the volume. Inspect uncertain operations before attempting another write.
