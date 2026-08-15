# NebulaOS

This is the front door for the project — releases, provenance, and general docs live here. Branch:
`main`. This isn't a source tree though — the actual code lives in
[NebulaOS-firmware](https://github.com/coreflake1/NebulaOS-firmware) and its three component repos.

**Related repos:**
- [NebulaOS-firmware](https://github.com/coreflake1/NebulaOS-firmware) — where the build actually happens
- [NebulaOS-kernel](https://github.com/coreflake1/NebulaOS-kernel) — Linux 6.6 fork, `openke` branch
- [NebulaOS-klipper](https://github.com/coreflake1/NebulaOS-klipper) — Klipper runtime fork, `master` branch
- [NebulaOS-guppyscreen](https://github.com/coreflake1/NebulaOS-guppyscreen) — touchscreen UI fork, `main` branch

No official consumer release exists yet, but the first hardware-qualified developer nightly is up —
see [Release Provenance](Release-Provenance). This is developer/advanced-testing territory: SSH,
root, raw partitions.

---

## Where to go from here

- [Architecture](Architecture) — how the five repos fit together
- [Developer Build](Developer-Build) — how a release is actually produced
- [Developer Installation](Developer-Installation) — putting a build on real hardware
- [Update & Rollback](Update-and-Rollback) — component vs. whole-image updates, and the automatic safety net
- [Recovery](Recovery) — what to do if something goes wrong
- [Release Provenance](Release-Provenance) — verifying what a release actually is
- [Repository Map](Repository-Map) — the five repos, in full

These pages summarize and link back to `NebulaOS-firmware`'s tracked docs, which are the real
source of truth — this wiki is for finding your way around, not a second copy.
