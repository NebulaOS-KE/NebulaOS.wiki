# Repository map

| Repo | Branch | What it is |
|---|---|---|
| **NebulaOS** (this repo) | `main` | Releases and the front door — not a source tree |
| [NebulaOS-firmware](https://github.com/coreflake1/NebulaOS-firmware) | `main` | Where the build actually happens, and where the canonical operational docs live |
| [NebulaOS-kernel](https://github.com/coreflake1/NebulaOS-kernel) | `openke` | Linux 6.6 kernel fork |
| [NebulaOS-klipper](https://github.com/coreflake1/NebulaOS-klipper) | `master` | Klipper runtime fork |
| [NebulaOS-guppyscreen](https://github.com/coreflake1/NebulaOS-guppyscreen) | `main` | Touchscreen UI fork |

Cross-project stuff — flashing, A/B slots, recovery, building — all lives in `NebulaOS-firmware`'s
`docs/` and wiki. This repo and the other three link back to it instead of keeping their own
copies.

**Is this the same as OpenKE?** No. [OpenKE](https://github.com/coreflake1/guppyscreen) is a
separate, independently-released project that shares an author and some history with NebulaOS, but
isn't the same project. Don't treat OpenKE's own docs as describing NebulaOS.
