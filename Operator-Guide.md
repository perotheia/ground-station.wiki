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

## 8 — Rollouts: one package to chosen devices

The **Rollouts** view has two buttons. **New Rollout** sends one package from the
Mender server to the devices you tick; one device is the everyday case while an
app is being developed. **Phased rollout** takes a named group of devices to a
published version of an app in several steps that you advance one by one.

In **New Rollout** you choose the package and tick the devices. The list has
every device that is *accepted* in Mender. Accepted means that its key was let
in once; it does not mean that the device runs. So each row also says:

- how the device is called: its own name or its address, and the first eight
  signs of its Mender id. Boards made from one image share a host name, so the
  host name is never used to tell them apart;
- what it has installed and which base runtime it runs. A package that does not
  run on that runtime is flagged in the row, and the Ground Station refuses it;
- **when it last asked the server**: "asked today" or "last asked 22 Dec". Mender
  keeps this by the day only (it writes the time at a day's first asking, by
  UTC), so the page claims no more than the day: "asked today" is not "is
  running now", and a board switched off an hour ago still reads "asked
  today". A device that has not asked on the present day is marked
  **silent**. Where the Ground Station can reach the board itself, the answer of
  its `com` service, which is of this moment, stands beside it.

A silent device can still be ticked (it may be switched on a minute later). A
line above the button then says that the rollout will wait for it. An unsigned
package brings its own warning, which must be confirmed.

After **Create Rollout** the rollout's own page opens. It shows each device with
Mender's state for it and the result:

- **success: committed on every device**: every device runs the new package and
  kept it;
- **rolled back to …**: a device took it, its processes did not stay up, and it
  went back by itself; the last lines of its update log are shown;
- **refused: still on …**: the device did not take it and nothing was changed;
- **in progress**. A device that asks the server is handed the rollout; one that
  has not asked since the rollout was made is waited for. From two minutes on
  the line says so: "waiting for *device*: it has not asked the server since the
  rollout was made, 14 min ago". This is a statement, not an error: a board that
  asks every half hour is well at minute 14. While no device has asked at all
  the line reads "not begun". Beside it is **Stop waiting: end the rollout**.
  The button is offered only while no device of the rollout is at work:
  ending a rollout also takes back what a device is installing at that
  moment. Nothing ends a rollout by itself; a person decides. A device that
  had not asked by then is not given the package any more and is listed as
  aborted; what another device had already kept stays kept. A device that is
  switched on later is told "no update available" and stays on what it runs.

In the list of rollouts, one that was ended before any device had been given
the package reads **ended: no device was given it**, and the action history
shows it as cancelled, never as done.

The same rule for "silent" is used in **Phased rollout** (the silent devices of
the chosen group are named: the step they are in waits for them) and in a
device's panel on the **Fleet** view.

## 9 — Vehicles: an update that all boards keep or none

Several boards can be one vehicle (**Fleet**, **Add device**, "one of several
boards of a vehicle"). The **Vehicles** view lists each vehicle with its boards
and updates them together: either every board keeps the new packages or every
board goes back to what it ran before. On the boards this is the work of the
vehicle's `ucm` service and of `theia-update` on each board; the page starts it
and shows it.

Packages for this are made with `theia release-swp … --together`; the
**Releases** view marks them "several boards". They are offered only here, not
in New Rollout.

**Update all boards** opens a dialog with one row for each board. Choose a
package for a board, or "leave as it is". Choosing one fills the same choice in
for the other boards; change those that get another one. A board that already
runs its package gets nothing and counts as done. The button names how many
boards change.

While an update runs, the page shows for each board what Mender says and what
the board itself says, and the state of the whole:

| The page says | What it means |
|---|---|
| under way | the boards are fetching, laying and checking their packages |
| every board runs it and waits for the word | all boards run the new packages and have checked them; none has kept them yet |
| kept: every board writes it down | the word to keep was given; the boards are making it lasting |
| done: every board runs it | every board kept it |
| taken back on every board | one board failed or stayed silent, or a person said so: every board runs again what it ran before, and the page names the board and the reason |
| broken: not every board kept it, a person is needed | the boards disagree; see below |

Who gives the word to keep is a setting of the vehicle. As shipped the vehicle
gives it itself as soon as every board has checked its package. With
`require_user_confirm` set in the vehicle's `ucm` configuration it waits for a
person, and the page offers **Keep it on all boards**. **Take it back** is
offered as long as nothing has been kept.

A board that has checked its package and is then not heard of any more is named
("switched off? Without it nothing is kept"), and the word to keep is not passed
on until every board has shown itself once more. A vehicle whose boards do not
all get there within the time allowed takes the update back by itself; the page
shows how much of that time is left.

After **broken** the page offers both ways out, each as one button: bring the
boards that went back to the new packages, or take the boards that kept them to
the former ones again.

The view's changing calls are `POST /api/vehicles/{id}/update`, `…/go` and
`…/back`; like every changing call of the Ground Station they need its key.

