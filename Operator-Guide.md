# Operator Guide

The full Ground Station deploy workflow: from an enrolled rig to a running app,
watched live in the Action History. This mirrors **Chapter 6** of the
[Theia Tutorial](https://github.com/perotheia/theia/wiki/Tutorial-6-Provision-Deploy)
— read that for the end-to-end context (building the app + Distribution first).

## 1 — Open the Ground Station

The GS is the fleet operator's web UI. The left nav is the whole workflow; the
badge top-right shows you're `authed` against the GS API.

![Ground Station — Deployment Management](img/ch06-deployment-board.png)

## 2 — Releases: your S3 planes

**Releases** is the operator's view of what was pushed to S3:

- **Runtime plane** (`theia release`) — the base `.deb` set per version/ABI.
- **Distributions** (`theia release-swp`) — your app SWPs.

The GS reads each `<key>/index.json` from S3; a freshly pushed runtime shows up on
the next Releases load.

![Releases & Distributions — the S3 planes](img/ch06-releases.png)

## 3 — Fleet: enrol a rig

**Fleet** lists enrolled devices with their fleet type, base runtime, app SWP, and
health.

![Fleet view — enrolled rigs](img/ch06-fleet.png)

Use **Connect Device ▾** to bring in a new board:

![Connect Device menu](img/ch06-connect-menu.png)

**Connect a new device** — the rig's Mender client is already checking in
(pending in Mender). The GS **SSH-probes the host IP** to prefill the Controller
ID and name, then dual-registers it (colony + Mender):

![Connect a new device — SSH-probe prefill](img/ch06-connect-new-device.png)

**Preauthorize** accepts the device so it can receive deployments:

![Preauthorize a device](img/ch06-preauth-device.png)

## 4 — Create a Distribution

A **Distribution** is the deployable unit: per-role `{abi, runtime_build,
swp_build}`. The GS resolves each board's ABI to the matching build.

![Create a Distribution](img/ch06-prepare-dist.png)

![Distribution selected — resolved role binding](img/ch06-distribution-selected.png)

## 5 — Deploy: select, bind, go

Pick the Distribution + the target boards. The deploy dialog binds each role to a
machine; **Deploy** fans it out.

![Deploy dialog — assign role → machine](img/ch06-deploy-dialog.png)

Behind one click, the GS fans out **per role**: the base plane goes to **colony**
(provision/orchestrate the runtime over SSH), the app plane to **Mender** (the SWP
overlay). Each is a separate Action.

## 6 — Action History: the deploy state machine

The **Action History** shows every per-board action (Orchestrate / Provision /
SWP) with a live status and a cancel control. Watch the deploy resolve:

![Action History — deploy pending](img/ch06-deploy-pending.png)

![Action History — resolved OK](img/ch06-action-history-ok.png)

An action that a runtime dependency isn't ready for stays **pending** (the
theia-swp app waits for the matching runtime), and the operator can **cancel** it
from the ACT column. A Deployment parent row groups the per-board fan-out.

## 7 — Iterate: new version, split, rollback

Push a new SWP version (`theia release-swp <app> --patch`), advance a Rollout, or
deploy a multi-board **split** Distribution:

![Split deploy — role bound per board](img/ch06-split-deploy-bound.png)

![Split deploy — Action History](img/ch06-split-action-history.png)

The app plane exchanges freely on a fixed runtime; a Rollout advances a device
group onto a new SWP with compatibility gating.

![Rollout — runtime compatibility gate](img/ch06-rollout-compat.png)
