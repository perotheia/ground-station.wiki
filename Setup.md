# Setup

Stand up the Ground Station: the Mender OTA gateway + the GS containers. The GS is
a standalone `docker compose` — it never compiles or checks out the Theia source;
its only coupling to the fleet is the `.mender` artifact contract.

Which keys the ground station holds and which it must never hold, and how boards, stations and people prove
themselves to it, are rules of the [security model](https://github.com/perotheia/theia/wiki/Security-Model) (sections 3, 7 and 10).

**What must be true of the network:** `gs-web` adds the API key to every `/api` call it
proxies (`web/nginx.conf.template`), so whoever can reach the web port can deploy to the
fleet without a key. That is why `docker-compose.yml` binds that port to `GS_BIND`, by
default the local address `127.0.0.1`: set it to the host's fleet-tailnet address, never
`0.0.0.0`.

## Components and bring-up

The one setup document is in the repository:
[`docs/INSTALL-FLEET-HOST.md`](https://github.com/perotheia/ground-station/blob/main/docs/INSTALL-FLEET-HOST.md).
It lists what runs (the Mender server, `gs-api`, `gs-web`, `colony-api`, `gs-s3`), installs
them with their secrets and `.env`, and gives the checks, the day-to-day commands and the
removal. Operating the result: [[Operator Guide|Operator-Guide]].

## The `.mender` artifact contract

The device's on-device side — the `theia-release` / `theia-swp` Mender update
modules, a few lines each that call `theia-update` — lives in the **theia repo** and
travels with the runtime (`theia-update` in the runtime `.deb`, the modules in the
manifest's `ota/`). The GS drives it *remotely*; it does not contain it.
The tarball shape is the only coupling:

```
<artifact>.mender
  └─ manifest/machines.json         {app, roles, arity, on, machines}
  └─ manifest/<machine>/{machine,executor,application}.json
  └─ bin/<fc>                        the app FC executables (overlay)
```

## Local docker fleet (dev mirror)

`theia rig up` (in a theia workspace) brings up `theia-{central,compute,frontal}`
+ a `theia-etcd` sidecar as host-network SSH rigs (:2201/:2202/:2203) — the local
mirror of a real fleet the GS provisions over SSH, exactly as the
[Tutorial](https://github.com/perotheia/theia/wiki/Tutorial-6-Provision-Deploy)
does.

## Fleet VPN prerequisites

`gs-api` mints per-rig Tailscale keys through the API when it provisions a rig: create an API access token in the **fleet** tailnet (Settings > Keys, max 90 days) and keep it only on this server at `~/.config/colony-fleet/ts_api_token` (mode 600); `TS_API_TOKEN_PATH` in `.env` names that file. The tailnet's tag policy (`tag:fleet-gs`, `tag:fleet-rig`) and the enrollment flow are in colony's [`docs/fleet-vpn.md`](https://github.com/perotheia/colony/blob/main/docs/fleet-vpn.md).
