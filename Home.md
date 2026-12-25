# Ground Station

The **cloud Ground Station** for a Theia fleet — the operator-facing surface for
**day-2 fleet operations**: enroll devices, plan and push software campaigns,
watch rollouts, and aggregate device health. It augments a Mender OTA backend
with a web UI and a small API.

![Ground Station — Deployment Management](img/ch06-deployment-board.png)

## Where it sits

```
                         Cloud / operator
                              │
                       Ground Station          ← web UI + API (this repo)
                    ┌─────────┴──────────┐
                  Mender GW   fleet ops   enroll
                    │           │           │
                    └── Mender Mgmt API + device pull ──┐
                                                        ▼
   colony (provision / orchestrate) ──runtime──►  fleet rigs (theia)
                                                   on-device: Mender client → theia-update → supervisor
                                                   (UCM, when several boards update together)
```

Two planes, two authorities behind one surface:

| Plane | Ships | Authority |
| --- | --- | --- |
| **Base / runtime** | supervisor + platform services | **colony** (SSH/Ansible) |
| **App / SWP** | the user's Functional Clusters (overlay) | **Mender** (OTA) |

The GS is a **separate concern from the on-device product** by design: fleet
tooling is a swappable adapter. Its only coupling to `theia` is the `.mender`
artifact contract the on-device `theia-release` update module consumes.

## Pages

- **[[Operator Guide|Operator-Guide]]** — the full deploy workflow: bring up a
  rig, enrol it, create a Distribution, deploy, and watch the Action History.
- **[[Setup]]** — stand up the Mender GW + the GS containers.

## The workflow at a glance

The left nav is the whole operator loop:

- **Deployment** — the deploy board (pick a Distribution → fan out to boards).
- **Fleet** — enrolled devices, base runtime, app SWP, health.
- **Releases** — the S3 runtime plane (what `theia release` pushed).
- **Distributions** — deployable app SWPs (what `theia release-swp` pushed).
- **Rollouts** — Mender / on-device transport state.

See the **[[Operator Guide|Operator-Guide]]** for the step-by-step.

## Related

- [Theia wiki](https://github.com/perotheia/theia/wiki) — the framework, and the
  full **[Tutorial](https://github.com/perotheia/theia/wiki/Tutorial)** (ch. 6 is
  the hands-on GS deploy).
- [colony](https://github.com/perotheia/colony) — the provision/orchestrate
  adapter the GS drives for the base plane.
