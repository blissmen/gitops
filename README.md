# Blissmen GitOps

Production desired state for StaySo Clean Solutions. Flux follows the directory
layout used by `blissmen/stratrelay-gitops`: workload manifests under `apps/`
and reconciliation manifests under `clusters/production/flux-system/`.

## Connect the production cluster

Use the existing Flux installation. Provision the read-only Git credential as
`flux-system/blissmen-gitops-read` using the cluster's secret provisioning
mechanism. Apply `bootstrap/sync.yaml` once to add this repository as a separate
source and reconcile its production path. The existing source continues managing
its workloads.

## Promote StaySo

1. Confirm that the `general` namespace exists and can pull the GHCR package
   using its `ghcr-pull` secret.
2. Pin the published image by digest in `apps/stayso-web/workload.yaml`.
3. Set the approved hostname in `apps/stayso-web/ingress.yaml` and configure its
   DNS, Cloudflare Tunnel route to Traefik, and edge TLS.
4. Set `suspend: false` in `clusters/production/flux-system/stayso-web.yaml` and
   merge the changes to main.
5. Verify the Flux Kustomization, the `general/stayso-web` rollout and pod
   readiness, and the site over public HTTPS.
