# Changes from upstream

Copied from the official Garage Helm chart: https://git.deuxfleurs.fr/Deuxfleurs/garage
(tag `v2.6.0`, path `script/helm/garage`). Garage is licensed under the AGPL-3.0; see `LICENSE`.

Changes (chart version `0.10.7-shirimiri.1`):

- `garage.defaultAccessKey.*` values (`accessKeyId`, `secretKey`, `existingSecret`, `bucket`).
- With `garage.singleNode=true` and a key configured, the pod starts with `--default-access-key`
  (or `--default-bucket` if `bucket` is set) and gets `GARAGE_DEFAULT_ACCESS_KEY`,
  `GARAGE_DEFAULT_SECRET_KEY` (and `GARAGE_DEFAULT_BUCKET`) from a Kubernetes Secret
  (`templates/default-access-key-secret.yaml`, or your `existingSecret`).
- Nothing changes when `defaultAccessKey` is left empty.

# Usage from ShiriMiri

Source: `git+https://github.com/ninoamine/shirimiri-charts.git?ref=master&path=garage`
(use a tag instead of `master` once one exists).

Values (YAML):

```yaml
garage:
  singleNode: true
  defaultAccessKey:
    accessKeyId: GK<24 hex characters>   # e.g. GK$(openssl rand -hex 12)
    bucket: my-bucket                    # optional
```

Secret value, entered in the secret field and never committed:

```
garage.defaultAccessKey.secretKey=<64 hex characters>   # e.g. $(openssl rand -hex 32)
```
