> These are developer notes. To use NextBSD, see the [documentation](https://www.nextbsd.org/documentation/).

# nextbsd-kernel-extensions-graphics wiki

How to write kernel extensions for NextBSD.

## Guides

- **[Writing a native kext](Writing-a-native-kext)** — start here. What a kext
  is, the smallest one that loads, dependencies between kexts, and a native
  device driver that binds real hardware: probe, attach, detach, packaging and
  proof.
- **[Porting a Linux driver](Porting-a-Linux-driver)** — vendoring a Linux
  DRM/GPU driver into the tree: the three layers, a staged procedure with a gate
  per phase, the failures that look like success, and the bochs port end to end.

## Reference in the repo

- [`graphics/README.md`](https://github.com/nextbsd/nextbsd-kernel-extensions-graphics/blob/main/graphics/README.md)
  — the measured drm-kmod gap inventory and the per-file licence table
- [`tools/`](https://github.com/nextbsd/nextbsd-kernel-extensions-graphics/tree/main/tools)
  — `ko2kext.sh`, the personality generators, `check-kext-symbols.py`
- [`.claude/skills/porting-linux-drivers-to-kexts/SKILL.md`](https://github.com/nextbsd/nextbsd-kernel-extensions-graphics/blob/main/.claude/skills/porting-linux-drivers-to-kexts/SKILL.md)
  — the condensed rule set the porting guide expands on
