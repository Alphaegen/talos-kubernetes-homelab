# CLAUDE.md

Talos Linux + Argo CD homelab on four Raspberry Pi 5 nodes (one control plane, three workers). The GitHub repository is **public**: never write secret values, kubeconfig/talosconfig contents, or generated machine configs into tracked files, and never print them. `output/`, `talosconfig` and `secrets.yaml` are gitignored; `.private/` (roadmap and plans) and `.claude/` are local-only via `.git/info/exclude`.

## Commands

```bash
scripts/validate.sh                      # the full check; the gating steps of the CI "Validate" job
RENDER_DIR=/tmp/rendered scripts/validate.sh   # keep rendered manifests (dir must not exist yet)
scripts/render-diff.sh [base-ref]        # how the rendered Applications differ from a ref (default HEAD)
```

`validate.sh` needs bash 4+ (`declare -A`; Homebrew bash on macOS), `helm`, `kustomize`, `kubeconform`, `yq` (mikefarah), `jq`, `go` and the `kyverno` CLI. It prints PASS/FAIL per step and only shows a step's output when it fails.

Narrower checks:

```bash
helm template infra-apps gitops/infra-helm                       # the Application chart
helm template infra-apps gitops/infra-helm -f gitops/infra-helm/ci/all-enabled-values.yaml
kustomize build --enable-helm gitops/infra-custom/<name>          # one kustomize source
kustomize build --enable-helm gitops/argocd                       # manually applied Argo CD
kyverno test gitops/infra-custom/kyverno/tests/<policy>           # one policy suite
cd gitops/infra-custom/pi5-fan-control && go test ./internal/curve -run TestName
```

Talos: `generate.sh` renders client config and per-node machine configs into `output/<hostname>/` from `nodes.yaml` + `patches/`; `apply.sh [hostname]` applies them (context `home-cluster`, `~/.talos/config`). kubeconform validates against the `X.Y.0` schemas of the minor in `KUBERNETES_VERSION` from `generate.sh` (the schema repository can lag new patch releases).

## Architecture

**Bootstrap boundary.** Talos, Cilium (`cilium/`, Kustomize + Helm, applied by hand per `cilium/README.md`) and Argo CD (`gitops/argocd/`, Kustomize + Helm, applied by hand) sit outside GitOps. Changing them in Git does nothing until someone renders and applies them; Renovate keeps their updates out of the routine groups for that reason. Everything else is reconciled by Argo CD from `main`.

**App-of-apps.** `gitops/root-application.yaml` (`app-of-apps`, `default` project, name must not change) renders the Helm chart `gitops/infra-helm`, whose templates are *only* Argo CD `Application`s and the two `AppProject`s. Each Application points at an upstream Helm chart, a local source under `gitops/infra-custom/<name>/`, or both (multi-source).

Before adding or changing an Application, AppProject, namespace or toggle, read `gitops/infra-helm/CLAUDE.md`. Never hand-write an Application: use the `infra.application` helper.

`validate.sh` discovers the local sources by rendering the chart with all toggles on and reading each Application's `path`/`helm` fields, then renders them the way Argo CD would (kustomization, chart with its value files, or a plain directory of top-level YAML). Upstream charts are not rendered in CI.

**Workloads and policy.** Before adding or changing anything under `gitops/infra-custom/`, read `gitops/infra-custom/CLAUDE.md` (workload conventions, Kyverno policy and exceptions, resource sizing).

## Docs

`GLOSSARY.md` (domain terms: child Application, sync wave, cascade delete, owns PVCs, ...), `docs/adr/` (architecture decisions), `docs/bootstrap.md` (full bootstrap and reconfiguration), `docs/control-plane-recovery.md` (single etcd member, snapshots, A/B rollback; protected disks), `docs/auth.md` (SSO and break-glass), `docs/policy.md` (policies, exceptions, enforce procedure), `gitops/infra-helm/README.md` (ownership, waves, deletion policy).

## Agent skills

### Issue tracker

GitHub Issues in `Alphaegen/talos-kubernetes-homelab` via `gh` (public). See `docs/agents/issue-tracker.md`.

### Triage labels

Default five-role vocabulary (`needs-triage`, `needs-info`, `ready-for-agent`, `ready-for-human`, `wontfix`). See `docs/agents/triage-labels.md`.

### Domain docs

Single-context: `GLOSSARY.md` and `docs/adr/` at the repo root (created lazily). See `docs/agents/domain.md`.
