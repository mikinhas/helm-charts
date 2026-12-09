# Recyclarr Helm Chart

Helm chart to deploy [Recyclarr](https://github.com/recyclarr/recyclarr) on Kubernetes.

Recyclarr syncs the quality profiles, quality definitions and custom formats maintained by the
[TRaSH Guides](https://trash-guides.info/) into Sonarr and Radarr, so release selection follows
well-maintained rules instead of the stock defaults.

Since v9 the Recyclarr image is a long-running server with a built-in scheduler (container
arguments no longer run the CLI). This chart runs it as a single-replica **Deployment**; syncs
follow the schedule in `settings`, or are triggered on demand with `kubectl exec`.

## Installation

```bash
helm repo add mikinhas https://mikinhas.github.io/helm-charts
helm install recyclarr mikinhas/recyclarr
```

## Configuration

| Parameter | Description | Default |
|-----------|-------------|---------|
| `image.repository` | Docker image | `ghcr.io/recyclarr/recyclarr` |
| `image.tag` | Image tag | `9.0.0` |
| `image.pullPolicy` | Pull policy | `IfNotPresent` |
| `settings` | Contents of `settings.yml` (map, merged with the defaults) | schedule + text logs |
| `settings.server.schedule.cron` | Sync schedule, evaluated in the `TZ` time zone | `0 4 * * *` |
| `settings.server.schedule.enabled` | Set to `false` to disable scheduled syncs | `true` |
| `apiKey.existingSecret` | Existing Secret holding the server API key (generated if empty) | `""` |
| `apiKey.secretKey` | Key of the API key in that Secret | `RECYCLARR_API_KEY` |
| `config` | Contents of `recyclarr.yml` (string, rendered with `tpl`) | commented example |
| `secrets` | Contents of `secrets.yml` (string), for `!secret` references | `""` |
| `envFrom` | Extra env sources, e.g. a Secret holding API keys | `[]` |
| `podEnvVars` | Environment variables | `TZ=Europe/Paris` |
| `persistence.enabled` | Keep Recyclarr's data dir (git clones, logs, state) across restarts | `false` |
| `resources` | CPU/Memory resource limits | `{}` |

### Configuration file

`config` is kept as a string so that Recyclarr's YAML tags (`!env_var`, `!secret`) are passed
through untouched. API keys are best injected from a Secret created outside the chart:

```bash
kubectl create secret generic recyclarr \
  --from-literal=SONARR_API_KEY=... \
  --from-literal=RADARR_API_KEY=...
```

```yaml
envFrom:
  - secretRef:
      name: recyclarr

config: |
  sonarr:
    sonarr:
      base_url: http://sonarr:80
      api_key: !env_var SONARR_API_KEY
      quality_definition:
        type: series
      quality_profiles:
        - trash_id: 58e8dc75731040612dd6f4ac0676bfd7  # [French MULTi.VF] HD Bluray + WEB (1080p)
          reset_unmatched_scores:
            enabled: true
      custom_format_groups:
        add:
          - trash_id: 158188097a58d7687dee647e04af0da3  # [Optional] Golden Rule HD
          - trash_id: a23c8675c79118544fd74153394fa589  # [Unwanted] Unwanted Formats French
```

Ready-made configurations for every TRaSH profile (1080p / 2160p, VO / VF / VOSTFR, anime,
German...) live in the [config-templates](https://github.com/recyclarr/config-templates)
repository: copy one under `config` and replace `base_url` / `api_key`.

### Settings

`settings` is rendered to `/config/settings.yml`. Add your own keys next to the defaults, for
instance local custom formats mounted through `volumes` / `volumeMounts`:

```yaml
settings:
  resource_providers:
    - name: local-radarr
      type: custom-formats
      path: /custom-formats/radarr
      service: radarr
```

`recyclarr.yml` is mounted in `/config/configs/`. The pod restarts whenever `settings` or
`config` change; an invalid configuration stops the server at startup (CrashLoopBackOff).

### Running a sync now

```bash
kubectl exec deploy/recyclarr -- recyclarr sync
```

Add `--preview` to log what would change without touching Sonarr or Radarr.

### Upgrading from chart 8.x

The CronJob is replaced by a Deployment. `schedule`, `timeZone`, `concurrencyPolicy`,
`startingDeadlineSeconds`, `*JobsHistoryLimit`, `backoffLimit`, `suspend` and `args` are gone:
move the schedule to `settings.server.schedule.cron`, and move any `settings.yml` you mounted
yourself into `settings`.
