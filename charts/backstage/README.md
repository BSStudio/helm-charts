# backstage

![Version: 0.10.0](https://img.shields.io/badge/Version-0.10.0-informational?style=flat-square) ![Type: application](https://img.shields.io/badge/Type-application-informational?style=flat-square) ![AppVersion: 1.6.0](https://img.shields.io/badge/AppVersion-1.6.0-informational?style=flat-square)

Internal member portal for Budavári Schönherz Stúdió, and the source of truth for member data.

**Homepage:** <https://github.com/BSStudio/backstage>

## Maintainers

| Name | Email | Url |
| ---- | ------ | --- |
| Budavári Schönherz Stúdió |  | <https://github.com/BSStudio/helm-charts> |

## Source Code

* <https://github.com/BSStudio/helm-charts/tree/main/charts/backstage>
* <https://github.com/BSStudio/backstage>

## Requirements

Kubernetes: `>=1.23.0-0`

| Repository | Name | Version |
|------------|------|---------|
| oci://registry-1.docker.io/cloudpirates | postgres | 0.23.0 |

## Upgrading

### 0.8.x to 0.9.0

Application 1.5.0 issues the workstation agents' tokens itself and no longer reads `config.AUTHENTIK_GROUP_COMPUTER_AGENTS`. Delete it from the release's values: left in place it still renders, but nothing reads it.

Every agent installed before 1.5.0 stops reporting as soon as the upgrade is deployed, until it is reinstalled from the portal. The [release notes](https://github.com/BSStudio/backstage/releases/tag/v1.5.0) describe the rollout.

The release's migration drops `Computer.agentSub`, which application 1.4.0 still reads. Rolling back to 0.8.x afterwards needs the database restored from a backup taken before the upgrade.

### 0.7.x to 0.8.0

Application 1.4.0 adds outgoing mail, short links and workstation accounts in Active Directory. Their settings are optional, and empty is a working state for each — the feature is dropped rather than failed.

```yaml
config:
  SMTP_HOST: smtp.example.com
  SMTP_USER: backstage
  SMTP_FROM: Backstage <noreply@example.com>
  SMTP_CONTACT: info@example.com
  CLOUDFLARE_ACCOUNT_ID: an-account-id
  CLOUDFLARE_KV_NAMESPACE_ID: a-namespace-id
  CLOUDFLARE_ANALYTICS_DATASET: short_link_clicks
  SHORT_LINK_BASE_URL: https://example.com/s
secrets:
  SMTP_PASSWORD: a-password
  CLOUDFLARE_API_TOKEN: a-token
```

Leave the `AD_*` settings empty until every existing member has an Active Directory account: once they are set, editing a member without one stops that member from changing their Authentik password. The [release notes](https://github.com/BSStudio/backstage/releases/tag/v1.4.0) describe the migration, and the order to set the rest up in.

Five database migrations ship with the release, and they only add to the schema. Rolling back to 0.7.x needs no restore, but `/admin/sync-jobs` and the audit log fail wherever they reach an entry that application 1.3.0 does not know.

### 0.6.x to 0.7.0

Application 1.3.0 removes the Drupal sync, and with it `config.DRUPAL_URL`, `secrets.DRUPAL_ADMIN_USERNAME` and `secrets.DRUPAL_ADMIN_PASSWORD`. Delete them from the release's values, or from `existingSecret`: left in place they still render, and the Drupal admin password stays in the Secret.

The release's migration deletes the Drupal sync jobs and drops `Member.drupalUserId`, which application 1.2.x still reads. Rolling back to 0.6.x afterwards needs the database restored from a backup taken before the upgrade.

### 0.5.x to 0.6.0

Application 1.2.0 renames the Drupal sync settings. `config.WEBSITE_URL`, `secrets.WEBSITE_ADMIN_USERNAME` and `secrets.WEBSITE_ADMIN_PASSWORD` become `config.DRUPAL_URL`, `secrets.DRUPAL_ADMIN_USERNAME` and `secrets.DRUPAL_ADMIN_PASSWORD`. The values are the same; only the keys change.

```yaml
# before
config:
  WEBSITE_URL: https://bsstudio.hu
secrets:
  WEBSITE_ADMIN_USERNAME: backstage
  WEBSITE_ADMIN_PASSWORD: a-password

# after
config:
  DRUPAL_URL: https://bsstudio.hu
secrets:
  DRUPAL_ADMIN_USERNAME: backstage
  DRUPAL_ADMIN_PASSWORD: a-password
```

Nothing fails loudly when this is missed. The old names are read by nothing and an empty `DRUPAL_*` is a supported state, so the sync stops quietly; `/admin/sync-jobs` filling with `SKIPPED` rows is the tell.

The release's other settings are optional, and empty is a working state for each — the feature is dropped rather than failed.

```yaml
config:
  # Holds one Authentik service account per workstation, and has to exist before they check in.
  AUTHENTIK_GROUP_COMPUTER_AGENTS: backstage-computer-agents
  WEBSITE_WEBHOOK_URL: https://example.hu/api/webhooks/members
  # The workstation ID is joined onto this, reaching nle4 at nle4.example.com.
  COMPUTER_RDP_HOST_SUFFIX: example.com
  COMPUTER_RDP_AD_DOMAIN: EXAMPLE
secrets:
  # Issued on the website's side, and shown there once.
  WEBSITE_WEBHOOK_TOKEN: a-token
```

Three more database migrations ship with the release, applied by the entrypoint as in 0.4.0 and covered by `config.MIGRATION_TIMEOUT` and the startup probe window.

Avatars now answer with `max-age=300`, which a CDN in front of the ingress has to be told to respect — on Cloudflare, a Cache Rule on `/avatars/*` with browser TTL at **Respect origin**. Left at the zone default the header is rewritten upward and replaced avatars stay cached for hours.

### 0.3.x to 0.4.0

Application 1.1.0 adds the Google Group sync and the calendar dashboard, which read four new settings: `secrets.GOOGLE_SERVICE_ACCOUNT_KEY`, `config.GOOGLE_GROUP_EMAIL`, `config.GOOGLE_ALUMNI_GROUP_EMAIL` and `config.GOOGLE_CALENDAR_ID`. Leaving them empty is a supported state — the Google sync jobs record themselves as `SKIPPED` and the dashboard drops the calendar widget — so the upgrade can land before the credentials exist.

```yaml
config:
  GOOGLE_GROUP_EMAIL: members@example.com
  GOOGLE_ALUMNI_GROUP_EMAIL: alumni@example.com
  GOOGLE_CALENDAR_ID: studio@group.calendar.google.com
secrets:
  # base64 of the downloaded service account JSON key
  GOOGLE_SERVICE_ACCOUNT_KEY: "eyJ0eXBlIjogInNlcnZpY2VfYWNjb3VudCIsIC4uLn0="
```

The service account needs the **MANAGER** role on `GOOGLE_GROUP_EMAIL`, and the calendar has to be shared with its address at "See all event details" — a share that never landed reads as a 404, not a 403.

The release also ships four database migrations, applied by the entrypoint before the server listens. They are covered by the existing `config.MIGRATION_TIMEOUT` and the startup probe window; with `persistence.enabled` and a `ReadWriteOnce` volume the chart already picks the `Recreate` strategy, so no second replica runs them concurrently.

### 0.2.x to 0.3.0

`config.BETTER_AUTH_URL` is renamed to `config.APP_URL`, following the rename in the application. The value is the same; only the key changes.

```yaml
# before
config:
  BETTER_AUTH_URL: https://backstage.example.com

# after
config:
  APP_URL: https://backstage.example.com
```

Nothing fails loudly when this is missed. The old key still renders into the ConfigMap, as an environment variable the application ignores, and `APP_URL` falls back to the chart default. Login then redirects to that default host, and the avatar URLs handed to Authentik point at it too.

## Values

| Key | Type | Default | Description |
|-----|------|---------|-------------|
| affinity | object | `{}` | Affinity for the deployment |
| autoscaling.enabled | bool | `false` | Controls whether autoscaling is enabled for the deployment. Scaling past one replica needs `config.AVATAR_STORAGE` set to "s3", or a ReadWriteMany volume. |
| autoscaling.maxReplicas | int | `10` | Sets the maximum number of application instances (replicas) that can be scaled up to during high demand |
| autoscaling.minReplicas | int | `1` | Defines the minimum number of application instances (replicas) to maintain, even during low demand |
| autoscaling.targetCPUUtilizationPercentage | int | `80` | Specifies the CPU utilization threshold at which autoscaling will be triggered to adjust the number of replicas |
| cacheSizeLimit | string | `"512Mi"` | Size limit for the Next.js cache emptyDir, where `next/image` writes what it optimizes |
| config | object | `{"AD_BIND_DN":"","AD_LDAP_CA_CERT":"","AD_LDAP_TLS_VERIFY":"","AD_LDAP_URL":"","AD_UPN_SUFFIX":"","AD_USERS_OU":"","APP_URL":"https://backstage.example.com","AUTHENTIK_CLIENT_ID":"","AUTHENTIK_GROUP_ADMIN":"","AUTHENTIK_GROUP_ALUMNI":"","AUTHENTIK_GROUP_API_CLIENTS":"backstage-api-clients","AUTHENTIK_GROUP_CANDIDATE":"","AUTHENTIK_GROUP_CANDIDATE_CANDIDATE":"","AUTHENTIK_GROUP_LEADERSHIP":"","AUTHENTIK_GROUP_LEADERSHIP_UUID":"","AUTHENTIK_GROUP_MEMBER":"","AUTHENTIK_ISSUER":"https://auth.example.com/application/o/backstage","AUTHENTIK_URL":"https://auth.example.com","AVATAR_STORAGE":"local","CLOUDFLARE_ACCOUNT_ID":"","CLOUDFLARE_ANALYTICS_DATASET":"","CLOUDFLARE_KV_NAMESPACE_ID":"","COMPUTER_RDP_AD_DOMAIN":"","COMPUTER_RDP_HOST_SUFFIX":"","COMPUTER_RDP_PORT":"3389","COMPUTER_SUBNETS":"","GOOGLE_ALUMNI_GROUP_EMAIL":"","GOOGLE_CALENDAR_ID":"","GOOGLE_GROUP_EMAIL":"","MIGRATION_TIMEOUT":"300","RUN_MIGRATIONS":"true","SHORT_LINK_BASE_URL":"","SMTP_CONTACT":"","SMTP_FROM":"","SMTP_HOST":"","SMTP_PORT":"587","SMTP_USER":"","WEBSITE_WEBHOOK_URL":""}` | Non-secret environment variables rendered into a ConfigMap. Keys are the literal names from <https://github.com/BSStudio/backstage/blob/main/.env.example>; empty values are dropped. `NEXT_PUBLIC_*` settings are absent because `next build` freezes them into the image. |
| config.AD_BIND_DN | string | `""` | Service account the app binds with, as a DN or a UPN |
| config.AD_LDAP_CA_CERT | string | `""` | Certificate of the domain controller as base64-encoded PEM, trusted instead of the system store |
| config.AD_LDAP_TLS_VERIFY | string | `""` | "false" skips verifying that certificate, exposing the bind password and every new account's initial password to anyone on the path. Wins over `AD_LDAP_CA_CERT`. |
| config.AD_LDAP_URL | string | `""` | Domain controller for the workstation accounts, e.g. `ldaps://dc.example.com:636`. Leave empty until existing members have accounts, see Upgrading. With this, `AD_BIND_DN`, `AD_USERS_OU`, `AD_UPN_SUFFIX` or `secrets.AD_BIND_PASSWORD` empty, the Active Directory jobs record as `SKIPPED`. |
| config.AD_UPN_SUFFIX | string | `""` | Right-hand side of each account's `userPrincipalName` |
| config.AD_USERS_OU | string | `""` | OU the member accounts live in, e.g. `OU=Members,DC=example,DC=com` |
| config.APP_URL | string | `"https://backstage.example.com"` | Publicly accessible URL. The OIDC callback and the avatar URLs handed to Authentik are built from it, so it has to match the ingress host and the redirect URI registered in Authentik. |
| config.AUTHENTIK_CLIENT_ID | string | `""` | OIDC client ID, also the audience the machine-to-machine API checks tokens against |
| config.AUTHENTIK_GROUP_ADMIN | string | `""` | Authentik group name that grants the ADMIN role |
| config.AUTHENTIK_GROUP_ALUMNI | string | `""` | UUID of the Authentik group for alumni ("öregtag") |
| config.AUTHENTIK_GROUP_API_CLIENTS | string | `"backstage-api-clients"` | Authentik group name a machine-to-machine API client must be in |
| config.AUTHENTIK_GROUP_CANDIDATE | string | `""` | UUID of the Authentik group for candidates ("stúdiós-jelölt") |
| config.AUTHENTIK_GROUP_CANDIDATE_CANDIDATE | string | `""` | UUID of the Authentik group for candidate candidates ("stúdiós-jelölt jelölt") |
| config.AUTHENTIK_GROUP_LEADERSHIP | string | `""` | Authentik group name that grants the LEADERSHIP role |
| config.AUTHENTIK_GROUP_LEADERSHIP_UUID | string | `""` | UUID of the common Leadership group in Authentik |
| config.AUTHENTIK_GROUP_MEMBER | string | `""` | UUID of the Authentik group for members ("stúdiós") |
| config.AUTHENTIK_ISSUER | string | `"https://auth.example.com/application/o/backstage"` | OIDC issuer, the Authentik application's provider URL. Blanking it takes down every auth route, not just login. |
| config.AUTHENTIK_URL | string | `"https://auth.example.com"` | Base URL of the Authentik instance, for its REST API |
| config.AVATAR_STORAGE | string | `"local"` | Avatar storage backend, "local" or "s3". "local" needs `persistence`. |
| config.CLOUDFLARE_ACCOUNT_ID | string | `""` | Cloudflare account the short links are published to. With this, `CLOUDFLARE_KV_NAMESPACE_ID` or `secrets.CLOUDFLARE_API_TOKEN` empty, links are saved but not published. |
| config.CLOUDFLARE_ANALYTICS_DATASET | string | `""` | Analytics Engine dataset the Worker writes clicks to. Empty, the click column is dropped. |
| config.CLOUDFLARE_KV_NAMESPACE_ID | string | `""` | Workers KV namespace the short link Worker reads |
| config.COMPUTER_RDP_AD_DOMAIN | string | `""` | NetBIOS name of the AD domain, prefilled as `DOMAIN\<Authentik username>`. Empty, the file carries no username. |
| config.COMPUTER_RDP_HOST_SUFFIX | string | `""` | Domain the workstation ID is joined onto for the `.rdp` download, reaching `nle4` at `nle4.example.com`. Empty, the download button is dropped from `/computers`. |
| config.COMPUTER_RDP_PORT | string | `"3389"` | Port written into the `.rdp` file |
| config.COMPUTER_SUBNETS | string | `""` | Subnets whose IP addresses the cards on `/computers` show, most important first, e.g. `192.168.1.0/24,203.0.113.0/24`. Empty or malformed, they show every reported one. |
| config.GOOGLE_ALUMNI_GROUP_EMAIL | string | `""` | Second list joined when a member becomes an alumnus. Unset, the alumni jobs land as `SKIPPED`. |
| config.GOOGLE_CALENDAR_ID | string | `""` | Studio calendar shown on the dashboard, shared with the service account's address at "See all event details". Unset, the widget is dropped rather than failing. |
| config.GOOGLE_GROUP_EMAIL | string | `""` | Main mailing list the member addresses are synced to. Unset, every Google job lands as `SKIPPED` and the reconciliation page reports nothing configured. |
| config.MIGRATION_TIMEOUT | string | `"300"` | Seconds the entrypoint waits for migrations before failing the container |
| config.RUN_MIGRATIONS | string | `"true"` | Apply database migrations from the entrypoint before the server starts |
| config.SHORT_LINK_BASE_URL | string | `""` | Where the Worker answers, path included, e.g. `https://example.com/s`. Set it wherever links are published: without it, links that redirect to each other are not refused. |
| config.SMTP_CONTACT | string | `""` | Reply-To of every letter, and Bcc of the welcome letter |
| config.SMTP_FROM | string | `""` | Sender of every letter, e.g. `Backstage <noreply@example.com>` |
| config.SMTP_HOST | string | `""` | SMTP relay for outgoing mail. With this or `SMTP_FROM` empty, letters record as `SKIPPED` and members cannot change their own email address. |
| config.SMTP_PORT | string | `"587"` | Port of the relay. 465 is TLS from the start, any other port negotiates STARTTLS. |
| config.SMTP_USER | string | `""` | Username on the relay. Empty, mail is sent without authenticating. |
| config.WEBSITE_WEBHOOK_URL | string | `""` | Member webhook of the website. Empty, or without `secrets.WEBSITE_WEBHOOK_TOKEN`, its jobs record as `SKIPPED`. |
| existingSecret | string | `""` | Read the sensitive environment variables from an existing Secret instead of `secrets`. Its keys must be the environment variable names, and GOOGLE_SERVICE_ACCOUNT_KEY its base64 form: nothing encodes it on this path. DATABASE_URL below stays chart-managed. |
| extraEnv | list | `[]` | Additional environment variables, appended to the container verbatim. Prefer `config` and `secrets`; entries here take precedence over both. |
| extraEnvFrom | list | `[]` | Additional envFrom sources appended to the container |
| extraVolumeMounts | list | `[]` | Additional volume mounts for the containers |
| extraVolumes | list | `[]` | Additional volumes to mount to the deployment |
| fullnameOverride | string | `""` | String to fully override `"backstage.fullname"` |
| image.imagePullPolicy | string | `"IfNotPresent"` | The logic of image pulling |
| image.repository | string | `"ghcr.io/bsstudio/backstage"` | The Docker repository to pull the image from |
| image.tag | string | `""` | Overrides the image tag whose default is the chart appVersion |
| imagePullSecrets | list | `[]` | Secrets for pulling the image from a private registry |
| ingress.annotations | object | `{}` | Additional ingress annotations |
| ingress.className | string | `""` | Defines which ingress controller will implement the resource |
| ingress.enabled | bool | `false` | Enable an ingress resource |
| ingress.hosts | list | `[]` | List of ingress hosts. Must match `config.APP_URL`, where the OIDC callback lands. |
| ingress.tls | list | `[]` | Ingress TLS configuration |
| initContainers | list | `[]` | Init containers to add to the deployment |
| lifecycle | object | `{}` | Container lifecycle hooks. A `preStop` sleep holds the pod open until its endpoint removal has propagated, and is charged against `terminationGracePeriodSeconds`. |
| livenessProbe | object | `{"failureThreshold":3,"initialDelaySeconds":10,"periodSeconds":10,"tcpSocket":{"port":"http"}}` | Liveness probe for the container. `tcpSocket`, not `/api/health`: that endpoint queries the database. |
| nameOverride | string | `""` | Provide a name in place of `backstage` |
| nodeSelector | object | `{}` | NodeSelector for the deployment |
| pdb.enabled | bool | `false` | Enable a PodDisruptionBudget. With a single replica `minAvailable: 1` blocks node drains. |
| pdb.maxUnavailable | string | `""` | Maximum unavailable pods (takes precedence over minAvailable when set) |
| pdb.minAvailable | string | `""` | Minimum available pods (used when maxUnavailable is unset; defaults to 1) |
| persistence.accessMode | string | `"ReadWriteOnce"` | Access mode for the volume. ReadWriteMany is required to run more than one replica while `config.AVATAR_STORAGE` is "local". |
| persistence.annotations | object | `{}` | Annotations to add to the PVC, e.g. `helm.sh/resource-policy: keep` to retain data on uninstall |
| persistence.enabled | bool | `true` | Claim a volume for `/app/storage`, where the app keeps uploaded avatars. With `config.AVATAR_STORAGE` set to "local" and this off, uploads fail on the read-only filesystem. |
| persistence.size | string | `"2Gi"` | Defines the amount of storage allocated for persistence |
| podAnnotations | object | `{}` | Optional additional annotations to add to the pods |
| podLabels | object | `{}` | Optional additional labels to add to the pods |
| podSecurityContext | object | `{}` | Pod-level security context, merged over chart defaults (fsGroup 65532 for volume writes) |
| postgres.auth.database | string | `"backstage"` | Name for a custom database to create |
| postgres.auth.password | string | `""` | Password for the custom user. Required, and must be URL-safe: it is interpolated into `secrets.DATABASE_URL`. |
| postgres.auth.username | string | `"backstage"` | Name for a custom user to create |
| postgres.containerSecurityContext.runAsGroup | int | `65534` | Run container processes with nobody group |
| postgres.containerSecurityContext.runAsUser | int | `65534` | Run container processes as non-root user nobody |
| postgres.containerSecurityContext.seccompProfile.type | string | `"RuntimeDefault"` | Use the container runtime default seccomp profile |
| postgres.enabled | bool | `true` | Enable the CloudPirates PostgreSQL chart. Refer to <https://github.com/CloudPirates-io/helm-charts/blob/main/charts/postgres> for possible values. |
| postgres.resources.limits.cpu | string | `"500m"` | The maximum amount of CPU the container can use |
| postgres.resources.limits.memory | string | `"512Mi"` | The maximum amount of memory the container can use |
| postgres.resources.requests.cpu | string | `"250m"` | Specifies the minimum amount of CPU that will be allocated to the container |
| postgres.resources.requests.memory | string | `"512Mi"` | Specifies the minimum amount of memory that will be allocated to the container |
| readinessProbe | object | `{"failureThreshold":3,"httpGet":{"path":"/api/health","port":"http"},"initialDelaySeconds":5,"periodSeconds":10}` | Readiness probe for the container |
| replicaCount | int | `1` | The number of replicas to deploy (ignored when autoscaling is enabled). Each replica keeps its own in-memory rate-limit counters for the machine-to-machine API. |
| resources.limits.cpu | string | `"1000m"` | The maximum amount of CPU the container can use |
| resources.limits.memory | string | `"1Gi"` | The maximum amount of memory the container can use |
| resources.requests.cpu | string | `"250m"` | Specifies the minimum amount of CPU that will be allocated to the container |
| resources.requests.memory | string | `"1Gi"` | Specifies the minimum amount of memory that will be allocated to the container |
| secrets | object | `{"AD_BIND_PASSWORD":"","AUTHENTIK_API_TOKEN":"","AUTHENTIK_CLIENT_SECRET":"","BETTER_AUTH_SECRET":"","CLOUDFLARE_API_TOKEN":"","GOOGLE_SERVICE_ACCOUNT_KEY":"","SMTP_PASSWORD":"","WEBSITE_WEBHOOK_TOKEN":""}` | Sensitive environment variables rendered into a Secret. Keys are the literal names from <https://github.com/BSStudio/backstage/blob/main/.env.example>. DATABASE_URL defaults to the bundled sub-chart; set it to point at an external database. |
| secrets.AD_BIND_PASSWORD | string | `""` | Password of `config.AD_BIND_DN` |
| secrets.AUTHENTIK_API_TOKEN | string | `""` | Authentik REST API token, used for the user and group syncs |
| secrets.AUTHENTIK_CLIENT_SECRET | string | `""` | OIDC client secret of the Authentik application |
| secrets.BETTER_AUTH_SECRET | string | `""` | Signing key for session cookies; the app will not start without it. `openssl rand -base64 32` |
| secrets.CLOUDFLARE_API_TOKEN | string | `""` | Cloudflare API token with Workers KV Storage Edit, plus Account Analytics Read for the click counts |
| secrets.GOOGLE_SERVICE_ACCOUNT_KEY | string | `""` | Google service account key for the group sync and the calendar read, as the downloaded JSON or already base64-encoded. The account needs the MANAGER role on `config.GOOGLE_GROUP_EMAIL`. |
| secrets.SMTP_PASSWORD | string | `""` | Password of `config.SMTP_USER` |
| secrets.WEBSITE_WEBHOOK_TOKEN | string | `""` | Bearer token for `config.WEBSITE_WEBHOOK_URL`. Issued on the website's side. |
| securityContext | object | `{}` | Run containers as a specific securityContext, merged over chart defaults (runAsUser 65532, the UID the image chowns its files to; readOnlyRootFilesystem; capabilities drop ALL) |
| service.port | int | `3000` | Port number for web traffic (passed to the container as `PORT`) |
| service.type | string | `"ClusterIP"` | Kubernetes service type for web traffic |
| serviceAccount.annotations | object | `{}` | Annotations to add to the service account |
| serviceAccount.automount | bool | `false` | Automatically mount a ServiceAccount's API credentials? |
| serviceAccount.create | bool | `true` | Specifies whether a service account should be created |
| serviceAccount.name | string | `""` | The name of the service account to use. If not set and create is true, a name is generated using the fullname template. |
| startupProbe | object | `{"failureThreshold":40,"httpGet":{"path":"/api/health","port":"http"},"initialDelaySeconds":10,"periodSeconds":10}` | Startup probe for the container. Its window must outlast `config.MIGRATION_TIMEOUT`: the entrypoint migrates before the server listens. |
| strategy | object | `{}` | Deployment update strategy. When empty, defaults to `Recreate` if persistence is enabled with a non-`ReadWriteMany` access mode (avoids a RWO volume deadlock on upgrade), otherwise Kubernetes' default RollingUpdate is used. |
| terminationGracePeriodSeconds | int | `60` | Grace period for shutdown. Next.js drains in-flight requests with no deadline of its own, and outgoing mail and syncs to other systems run inside the request that triggered them. |
| tolerations | list | `[]` | Tolerations for the deployment |
