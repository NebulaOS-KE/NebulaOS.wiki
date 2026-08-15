# Repository map

| Repo | Branch | Role |
|---|---|---|
| **NebulaOS** (this repo) | `main` | End-user release/front-door repo — not a source tree |
| [NebulaOS-firmware](https://github.com/coreflake1/NebulaOS-firmware) | `main` | Integration/build authority — canonical operational docs live here |
| [NebulaOS-kernel](https://github.com/coreflake1/NebulaOS-kernel) | `openke` | Linux 6.6 kernel fork |
| [NebulaOS-klipper](https://github.com/coreflake1/NebulaOS-klipper) | `master` | Klipper runtime fork |
| [NebulaOS-guppyscreen](https://github.com/coreflake1/NebulaOS-guppyscreen) | `main` | Touchscreen UI fork |

Canonical, cross-project operational procedures (flashing, A/B slots, recovery, build) live in
`NebulaOS-firmware`'s `docs/` and wiki — this repo and the other three link back rather than
duplicating.

**Is OpenKE part of NebulaOS?** No. [OpenKE](https://github.com/coreflake1/guppyscreen) is a
separate, independently-released project that shares an author and some engineering lineage with
NebulaOS but is not part of it. Don't treat OpenKE's own documentation as describing NebulaOS.
