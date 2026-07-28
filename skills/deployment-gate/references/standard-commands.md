# Standard Commands — Vetted Deployment Vocabulary

Commands drawn from this list are pre-agreed and pass the gate's "standard" check.
Edit this file for your environment; every addition should be reviewed by the Leader once.

## Inspection (always safe, always allowed)
- kubectl get pods|svc|deploy|ingress -n <namespace>
- kubectl describe <resource> <name> -n <namespace>
- kubectl logs <pod> -n <namespace> [--tail=200]
- kubectl rollout status deploy/<name> -n <namespace>
- kubectl diff -f <manifest.yaml> -n <namespace>

## Deployment (standard path)
- kubectl apply -f <manifest.yaml> -n <namespace>       # after advisor GO
- kubectl rollout restart deploy/<name> -n <namespace>  # listed in manifest only
- kubectl rollout undo deploy/<name> -n <namespace>     # the standard rollback

## Database (containerized, migrations only)
- docker run --rm <init-image> alembic upgrade head     # standard initialization/upgrade
- alembic current / alembic history                     # inspection

## Explicitly NON-STANDARD (require Leader approval every time)
- kubectl delete <anything>
- kubectl scale --replicas=0
- helm uninstall
- Any DROP / TRUNCATE / destructive SQL outside a reviewed migration
- Any command against a context/namespace not named in the plan
