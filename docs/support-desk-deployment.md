# Support Desk deployment runbook

## Architecture

- Application repository: r4mirezz/support-desk
- Deployment repository: r4mirezz/kubernetes-homelab
- Manifest directory: apps/support-desk
- Kubernetes namespace: training
- Flux GitRepository: flux-system/homelab
- Flux Kustomization: flux-system/support-desk

GitHub Actions publishes the image and opens a deployment PR.
Merging that PR into kubernetes-homelab/main allows Flux to deploy it.
Flux currently manages only the Support Desk Deployment and Service.
Pruning is disabled.

## Release

1. Merge tested application changes into support-desk/main.
2. Run "Publish container image" against main with an unused release version.
3. Confirm the checks, publish, and deployment-PR jobs succeed.
4. Open the generated PR in kubernetes-homelab.
5. Verify that only the intended image digest changes.
6. Merge the deployment PR.
7. Allow approximately 1–2 minutes for Flux to detect the commit.

## Verify

Run on the control-plane EC2:

```bash
flux get sources git -n flux-system
flux get kustomizations -n flux-system
kubectl rollout status deployment/support-desk -n training --timeout=180s
kubectl get pods -n training -l app=support-desk -o wide
kubectl get deployment support-desk -n training \
  -o jsonpath='{.spec.template.spec.containers[0].image}{"\n"}'
```

Confirm Flux is Ready, the rollout completed, and the deployed digest
matches the deployment PR. Check the ticket list and a ticket details page
through the usual port-forward.

## Rollback

1. Open the merged deployment PR in GitHub.
2. Click Revert to create a rollback PR.
3. Review the diff and confirm the intended previous image digest.
4. Merge the rollback PR.
5. Repeat the verification steps above.

If GitHub cannot generate the revert, create a branch and PR that restores
the intended previous digest manually.

An image rollback does not reverse database migrations.
Check database compatibility before rolling back a release with schema changes.

## Troubleshooting

"Reconciliation in progress" can be temporary during a rollout.
If it persists or the rollout times out, inspect:

```bash
kubectl get pods -n training -l app=support-desk
kubectl describe deployment support-desk -n training
kubectl describe kustomization support-desk -n flux-system
kubectl logs -n training -l app=support-desk --tail=50 --prefix
```

Describe an affected Pod to inspect scheduling, image-pull, and probe events:

```bash
kubectl describe pod POD_NAME -n training
```

Check PostgreSQL when application readiness fails:

```bash
kubectl get statefulset postgres -n training
kubectl get pod postgres-0 -n training
```

Avoid including credentials or sensitive application data in shared logs.

## Credentials and ownership

- Flux reads Git using a dedicated read-only deploy key.
- ghcr-pull provides private container-image access.
- support-desk-db provides the application's database password.
- HOMELAB_REPO_TOKEN lets the publishing workflow open deployment PRs.
  It expires and must be renewed before expiry.

Keep credentials out of Git.

Change Git-managed application settings through deployment PRs.
Flux may overwrite manual changes to fields it manages.
Do not rely on kubectl rollout undo as a persistent GitOps rollback.

Terraform manages EC2 instances and security groups.
Kubernetes and the EBS CSI driver manage application persistent volumes.
