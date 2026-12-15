# HANDOFF — where golang-web stands

Resume point for work on this repo. Durable facts and the backlog are in [CLAUDE.md](CLAUDE.md);
the VKS runbook has its own [vks/HANDOFF.md](vks/HANDOFF.md). Keep this file short: replace its
content when the state changes, do not append history (git has it).

## State — 2026-12-15

**v0.0.5 is released and signed** (`0.0.5`, `0.0`, `0`, `latest` = `sha256:cbd47f21…565d`, amd64 +
arm64; `cosign verify` passes for the v0.0.5 identity and fails for v0.0.4). It closes `/shutdown`:
the image serves it only with `ENABLE_SHUTDOWN=true`. `/healthz` reports the real build time.
**`main` is protected**: `static-check`, `build` and `test` are required and the branch must be
up to date. A PR that touches only files CI ignores (this file, README.md) gets no checks; merge
it with `gh pr merge <n> --squash --admin`. No PR is open; `main` (`9b8773e`) is green.

- **Go 1.27.5 everywhere** (#495, by hand). `main` had been failing `vulncheck` on GO-2026-7052
  (net/http/internal/http2) and GO-2026-7038 (encoding/json), so every PR failed
  `static-check`. Renovate opened its own `renovate/go-toolchain` PR (#497) a minute later,
  changing go.mod, `.mise.toml` and the Dockerfile together; it auto-closed when #495 merged.
- **PlantUML is held at 1.2026.9** (#498): `renovate.json` caps it below 1.2026.10, which draws a
  deprecation banner into the C4 diagram (plantuml-stdlib/C4-PlantUML#423). The fix is
  C4-PlantUML PR #422; a review comment pointing out three doc problems in it was posted from
  the owner's account. The CLAUDE.md backlog entry has the steps to remove the cap.
- **Tool bumps** (#484, Renovate): mise 2026.12.6, golangci-lint 2.16.0, shellcheck 0.12.0,
  hadolint 2.16.1, trivy 0.77.0, govulncheck 1.11.0, act 0.2.99, helm 4.3.3, cosign 3.1.6,
  Renovate CLI 45.30.2. Renovate is running and merges its own PRs.
- **The C4 pin is complete** (#499): a claim that `v2.14.0` pulls C4 files from `master` was
  wrong and is closed as refuted in CLAUDE.md. A change that fetched the C4 files for
  `make diagrams` was built and dropped by the owner.
- **CI runs on Ubuntu 26 now:** `main`'s run 49470644459 ran on `ubuntu-26.04` and passed.
  The tag-only `docker` job has not run there yet.
- **Local Renovate CLI:** 45.x needs node `^24.22.3`; this host's mise node (`node = "24"`)
  is 24.21.0, so `npx renovate --platform=local` exits 1 ("Unsupported node environment")
  after printing its lookup. `mise upgrade node` should fix it (not run). `make
  renovate-validate` passes as is.
- **Unchanged rules:** `k8s/golang-web.yaml` pins 0.0.5; deploy `main`, never a release tag;
  after every release, merge Renovate's `golang-web image` PR yourself once its `static-check`
  (`make check-image-pin`) is green, and never `--admin` it past a red one. vks door A stays
  ClusterIP + port-forward.

## Next

0. **In progress since 2026-10-10: the `vks/` end-to-end story.** Plan, decisions and phases:
   [vks/PLAN.md](vks/PLAN.md). Start at the first phase not marked done there.
1. **Close two CLAUDE.md backlog entries that have now been seen in production:**
   *`ubuntu-latest` moves to Ubuntu 26* (run 49470644459 above; the `docker` job on Ubuntu 26
   moves to item 2), and *A Go release reached go.mod before its Docker image existed* (#497
   changed all three files in one PR). Keep that entry's "Still open" part (an index pinned
   before Docker Hub adds arm64) as its own entry.
2. **At the next tag:** read the `docker` job's `Smoke test` step; it is the first run of
   `make image-smoke` in CI, the first release signed with `.mise.toml`'s cosign (now 3.1.6,
   installed by mise-action), and the first `docker` job on Ubuntu 26. The `Check the cosign
   on PATH` and `Verify the signature` steps must pass, or no tag is published. Then, on
   Renovate's `golang-web image` PR: `gh pr view <n> --json autoMergeRequest` is null while it
   is open, and its `static-check` log shows `check-image-pin` passing for the new version
   before you merge it.
3. **When a C4-PlantUML release includes #422:** bump `C4_PLANTUML_VERSION` and the `.puml`
   `!include` URL to it, delete the PlantUML cap in `renovate.json`, then on Renovate's PlantUML
   PR run `make diagrams` and check the PNG has no banner before committing.
   Watch: `gh pr view 422 --repo plantuml-stdlib/C4-PlantUML --json state`.
4. **Next README walk** (needs the owner's machines). These paths have never been walked:
   - the Debian fallback when `sudo` is missing (`su -c …`);
   - a bare Mac, from the Homebrew installer on;
   - the blocks pasted into macOS `/bin/bash` 3.2;
   - push steps 1 and 5;
   - the cluster's own kubeconfig file (`~/.kube/kind-golang-web.yaml`).

   Then update *Tested platforms*.

The open, not-urgent items are in CLAUDE.md → Upgrade Backlog.

## Limits on a session

- It may not start the lab or open the `ssh -N -R` tunnels to the Mac; the owner does both.
- It cannot run the Homebrew installer on the Mac: `sudo -v` there asks for the login password
  even though `m1` has passwordless sudo for commands.
- Workflow run logs from before 2026-10-02 are gone (the owner had every run but the newest
  deleted). What the release run and the Ubuntu 26 probe showed is in CLAUDE.md's backlog.

## Environment

- **This host** (checked 2026-10-07): no tunnels, KinD clusters, worktrees or golang-web test
  containers; `make e2e` creates a cluster when needed. Clean test containers need
  `--network host` here: on Docker's default network every DNS lookup took 5 s. Not from this
  repo and left alone: two `nodejswebapp-builder` containers in podman and the docker
  `multi-platform-builder` buildx container. Podman has no registry login. Local images:
  `golang-web:latest` in both engines and `v0.0.4-kind` in docker.
- **The Mac:** an M2 with 16 GB at `ssh m1@62.210.166.48`, macOS 26.6.1 (it replaced the M1 on
  2026-09-30). Checked 2026-10-07: podman machine and Colima stopped, no clone, no mise, no Lima VM. Left
  on it as of 2026-10-05: Homebrew, podman, Colima, `vcf`, kubectl v1.36.2, passwordless sudo,
  `~/.kube/config` (28 bytes, written by kind), an empty `~/.local/state`, and a `kind` network
  inside the Colima VM. It is kept for vks-airgap-cicd. See vks/HANDOFF.md before deleting it.
- **The nested vSphere lab** (`~/projects/nested-vsphere-lab`, used by `vks/`): it is the owner's
  to start and stop (`make -C ~/projects/nested-vsphere-lab lab-start` took about an hour on
  2026-10-05). Its `esxi01` VM was running when last seen (2026-10-07 03:15 UTC); the owner
  stopped and started it several times on 2026-10-06 and 07. On 2026-10-06 at 15:11 the kernel
  OOM killer killed it, because a session had filled `/tmp` (RAM on this host) with test-VM
  disks; nothing inside the lab was checked after that unclean stop. **Keep VM disks and other
  large files on real disk (for example `~/.cache`), never in the scratchpad.** After the last
  walk Harbor's `apps` project had no `golang-web` repository and no robot, and the guest
  cluster's `golang-web` namespace was deleted by step 10.
