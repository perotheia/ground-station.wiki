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

## 3 — Fleet: add a device

**Fleet** is one list of every device the GS knows: Mender devices and
base-plane-only (colony) rigs. Each row shows the device name, its source
(`Mender + colony` or `colony only`), role, address, group, base runtime, app,
Mender auth, the **Com** badge (`mTLS` / `plaintext` / `down` / `unknown`) and the
last run.

![Fleet view — enrolled rigs](img/ch06-fleet.png)

**Add device** brings in a new board. The dialog asks for four things:

- **Name** — lower-case letters, digits and `-`. It becomes the device identity:
  Mender id, certificate name, VPN host name. There is no MAC or controller id
  to type.
- **Address** — an IPv4 address or host name the Ground Station can ssh to now.
- **SSH user** — a user on the board that accepts the GS's ssh key and can run
  sudo without a password.
- **Role** — `master` or `zonal`.

The GS first checks ssh (8 s). When the check fails the dialog says why: the
board cannot be reached; the user does not accept the GS's ssh key (the dialog
shows the key and the line to add to `~<user>/.ssh/authorized_keys`; do that,
then press **Add device** again); the board's ssh host key is not the one seen
before; the user cannot run sudo.

Then the board is provisioned in the background and the **run drawer** opens:
the list of tasks with each one's result (ok / changed / skipped / failed) and,
at the end, "`<name>` is provisioned" with the VPN IP, the date the certificate
is valid until, whether the device was accepted in Mender, the rig class and
what was skipped by design. A failed run shows the failing task and its message.
Pressing **Add device** again for a board whose run is still going answers
"already running" and offers to open that run.

The GS accepts the device in Mender by itself, and only the pending request
whose identity is the device name and whose key is the key provision read from
the board. When that does not match, the run says so and the device is left for
you to accept by hand.

**Deploy runtime** on a row picks a version from the runtime plane and installs
it on that device; its progress is shown in the same run drawer.

The three screenshots below show the earlier "Connect Device" dialogs, which the
UI no longer has; they wait to be retaken (so does the Fleet view above):

![Connect Device menu](img/ch06-connect-menu.png)

![Connect a new device — SSH-probe prefill](img/ch06-connect-new-device.png)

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
