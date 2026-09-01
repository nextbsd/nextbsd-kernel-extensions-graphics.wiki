# Porting a Linux DRM driver to a NextBSD kernel extension

**Status:** design / working reference
**Audience:** anyone adding a driver to `nextbsd-kernel-modules`
**Scope:** what a NextBSD kext *is*, how to build the simplest possible one, and
the staged procedure for turning a Linux DRM driver into one.

Sources for everything below: the tree itself (`graphics/`, `tools/`,
`.github/workflows/build.yml`) and
`.claude/skills/porting-linux-drivers-to-kexts/SKILL.md`, which records the
failures that produced these rules. Where a rule cost a CI cycle to learn, this
document says so — the reason is the part that stops it being re-learned.

---

## Part 1 — What a kernel extension is here

### 1.1 It is a FreeBSD `.ko` in an Apple bundle

NextBSD does not have a second kernel-module format. A kext is a **directory**
that wraps an ordinary FreeBSD kernel module together with metadata the
userland loader and the in-kernel matcher can read *before* the module is
loaded.

```
BochsGraphics.kext/
  Contents/
    Info.plist                    identity, dependencies, device-match table
    MacOS/BochsGraphics           the .ko, byte-for-byte
    Resources/firmware/           optional blobs, found by firmware(9)
```

`kextload` on a bundle ends in a `kldload` of `Contents/MacOS/<Name>`. Nothing
about the ELF changes. This matters constantly while debugging: every
`kldload`-era rule — `MODULE_DEPEND`, `EXPORT_SYMS`, linker sets, ENOEXEC on an
unresolved symbol — still applies verbatim inside the bundle, and the bundle
adds a second layer of things that can be wrong on top.

The converter is [`tools/ko2kext.sh`](https://github.com/nextbsd/nextbsd-kernel-modules/blob/main/tools/ko2kext.sh).

### 1.2 What the `Info.plist` keys actually do

| key | who reads it | effect |
|---|---|---|
| `CFBundleExecutable` | `kextload` | which file under `MacOS/` to `kldload` |
| `CFBundleIdentifier` | dependency resolution | the name other kexts depend on |
| `OSBundleLibraries` | the OSKext engine / `kextdeps` | load-order graph: load these first |
| `IOKitPersonalities` | the in-kernel IOService matcher | **which devices bind this driver** |
| `OSBundleRequired` | boot | `Root` = available at root-mount time |

Two of those are the whole reason the bundle exists:

- **`OSBundleLibraries` is the load-order graph.** `MODULE_DEPEND` inside the
  `.ko` tells the *kernel linker* which symbols to search; `OSBundleLibraries`
  tells *userland* what to load first. Both are needed, and they are declared
  in different places, so they drift. Keep them in sync deliberately.
- **`IOKitPersonalities` is the match table.** This is what makes a kext load
  *on device match* rather than at boot — `card0` appearing with no `kextload`
  at all is the property the boot test asserts (`GFX-AUTOLOAD`).

### 1.3 The two load paths

```
explicit:   kextload Foo.kext ──► resolve OSBundleLibraries ──► kldload each .ko
automatic:  PCI device present ──► matcher reads IOKitPersonalities
                                ──► kextd loads the winning bundle ──► newbus attach
```

A driver can succeed at the first and fail silently at the second. "Loaded" and
"bound" are different claims, and `kldstat` only proves the first one. See §5.

### 1.4 The match word

`IOPCIPrimaryMatch` entries are `device << 16 | vendor`, as a hex string:

```
1234:1111  ->  0x11111234     qemu stdvga / -device bochs-display
4321:1111  ->  0x11114321     Simics
80ee:beef  ->  0xbeef80ee     VirtualBox
```

Personalities are **generated from the driver's own PCI id table**, never
hand-written — see `tools/gen-bochs-personalities.sh`, which parses
`bochs_pci_tbl[]` and then asserts the qemu id survived the parse. A driver bump
that adds or drops a device is picked up for free; a broken parse fails the
build instead of shipping an empty match table.

---

## Part 2 — Fundamentals by example

### 2.1 The smallest possible kext

Two files. This is a complete, loadable NextBSD kernel extension.

`hello.c`:

```c
#include <sys/param.h>
#include <sys/kernel.h>
#include <sys/module.h>
#include <sys/systm.h>

static int
hello_modevent(module_t mod __unused, int type, void *arg __unused)
{
	switch (type) {
	case MOD_LOAD:
		printf("hello: loaded\n");
		return (0);
	case MOD_UNLOAD:
		printf("hello: unloaded\n");
		return (0);
	default:
		return (EOPNOTSUPP);	/* MOD_QUIESCE, MOD_SHUTDOWN */
	}
}

static moduledata_t hello_moduledata = {
	"hello",		/* module name — must match DECLARE_MODULE */
	hello_modevent,
	NULL
};

DECLARE_MODULE(hello, hello_moduledata, SI_SUB_DRIVERS, SI_ORDER_MIDDLE);
MODULE_VERSION(hello, 1);
```

`Makefile`:

```make
KMOD=	hello
SRCS=	hello.c

.include <bsd.kmod.mk>
```

Build it against the same kernel source the target kernel was built from — that
is the entire reason this repo exists rather than using stock `kmod` packages:

```sh
make SYSDIR=/usr/src/sys
```

Wrap and load:

```sh
tools/ko2kext.sh -o kexts hello.ko Hello org.nextbsd.kext.hello
kextload kexts/Hello.kext
kldstat | grep hello
dmesg | tail -1                 # hello: loaded
kextunload kexts/Hello.kext
```

Four things in that tiny file are load-bearing:

1. **`DECLARE_MODULE` is what makes the file a module.** Without it the `.ko`
   still links, and `kldload` rejects it with `ENOEXEC` — "Exec format error",
   which reads like a corrupt file and is not. This exact failure is why DRM
   drivers here use `LKPI_DRIVER_MODULE` instead of Linux's
   `drm_module_pci_driver()`: the latter emits only SYSINITs and never declares
   a module (§4.3).
2. **`MOD_LOAD` returning non-zero aborts the load.** Every resource acquired
   before the failing step has to be released on that path — including, for DRM,
   the fictitious memory range (§5.4).
3. **The `moduledata_t` name is the KMOD name**, not the bundle name.
   `kldstat` shows the *bundle* binary (`BochsGraphics`), `kldstat -v` shows the
   module inside it (`bochs`). Grepping for the wrong one is how a test passes
   by luck.
4. **`SI_SUB_DRIVERS` / `SI_ORDER_MIDDLE`** is the ordinary driver slot. Order
   matters against console drivers in particular — base's `virtio_gpu`
   registers at `VD_PRIORITY_GENERIC+10` against `efifb`'s `+1`, so merely
   compiling it into a kernel displaces a console driver that works. Loadable-only
   is a deliberate choice for that driver.

### 2.2 Adding a dependency

Split the example: `hello_lib` exports a function, `hello_user` calls it.

In `hello_lib.c`:

```c
int hello_answer(void);

int
hello_answer(void)
{
	return (42);
}
```

`hello_lib/Makefile` needs one non-obvious line:

```make
KMOD=		hello_lib
SRCS=		hello_lib.c
EXPORT_SYMS=	YES		# without this, every global is stripped

.include <bsd.kmod.mk>
```

> **`EXPORT_SYMS` restricts, it does not enable.** The default is `NO`, which
> strips every global symbol. Any module another module links against needs
> `EXPORT_SYMS=YES`. This is why the DRM helpers are built once as a shared
> module rather than bundled per-driver — two drivers exporting the same helper
> symbols collide.

In `hello_user.c`:

```c
MODULE_DEPEND(hello_user, hello_lib, 1, 1, 1);	/* min, pref, max version */
```

> **`MODULE_DEPEND` is depth-1.** `kern_linker.c` looks up symbols in
> `file->deps[]` with `deps = 0` — transitive dependencies are **not**
> searched. Declare every module you use *directly*, even when a dependency
> already depends on it. This is why `i915kms` re-declares `linuxkpi` and
> `dmabuf`.

Then mirror the edge in the bundle so userland loads them in order:

```sh
tools/ko2kext.sh -o kexts hello_lib.ko HelloLib org.nextbsd.kext.hellolib
tools/ko2kext.sh -o kexts -l org.nextbsd.kext.hellolib \
    hello_user.ko HelloUser org.nextbsd.kext.hellouser
```

`MODULE_DEPEND` and `-l` are the same fact stated to two different loaders.
Getting only one right gives you either a kext that loads out of order or one
that loads and cannot resolve.

### 2.3 Adding a device match

To bind PCI `1af4:1050` (say), the personality block injected with `-p` is:

```xml
	<key>IOKitPersonalities</key>
	<dict>
		<key>HelloGraphics</key>
		<dict>
			<key>CFBundleIdentifier</key>
			<string>org.nextbsd.kext.hellographics</string>
			<key>IOClass</key>
			<string>HelloGraphics</string>
			<key>IOProviderClass</key>
			<string>IOPCIDevice</string>
			<key>IOPCIPrimaryMatch</key>
			<string>0x10501af4</string>
			<key>IOProbeScore</key>
			<integer>10000</integer>
		</dict>
	</dict>
```

```sh
tools/ko2kext.sh -o kexts -p pers/HelloGraphics.iokitpersonalities \
    -l org.nextbsd.kext.iographics \
    hello_gfx.ko HelloGraphics org.nextbsd.kext.hellographics
```

That is the entire fundamentals surface. Everything after this point is
specific to the fact that the driver being wrapped is 700–7000 lines of Linux.

---

## Part 3 — Why DRM is harder: the three layers

A missing piece lives in exactly one of these, and picking the wrong one means
either carrying a patch forever or waiting on someone else:

| layer | repo | holds |
|---|---|---|
| LinuxKPI | FreeBSD **base** (`sys/compat/linuxkpi`) | the Linux kernel API shims |
| drm-kmod | `freebsd/drm-kmod` | vendored Linux DRM + FreeBSD glue |
| **ours** | `nextbsd-kernel-modules/graphics/` | whatever the two above omit |

We control layer 3 only. `graphics/drm_extra_helpers/` is the bucket for
"things drm-kmod does not ship or does not compile", built once and exported so
several drivers share it.

**Check what drm-kmod *builds*, not what it *contains*.** It ships files no
Makefile compiles: `drm_format_helper.c` sits in the tree with its
`EXPORT_SYMBOL`s intact and is built by nothing, so `drm_format_conv_state_*`
exists in source and in no `.ko`. It also ships *stub* headers — its
`include/drm/drm_gem_atomic_helper.h` is 15 lines declaring one function where
Linux's is 154, so the entire shadow-plane API is simply absent.

The measured 6.12-lts inventory is in
[`graphics/README.md`](https://github.com/nextbsd/nextbsd-kernel-modules/blob/main/graphics/README.md). The headline finding
holds: **the cost of a small virtual-GPU driver is the helper layer, not the
driver.**

At build time `graphics/` is overlaid onto an otherwise untouched drm-kmod
checkout, so that checkout stays rebaseable:

```sh
cp   graphics/drivers/gpu/drm/*.c  /tmp/drm-kmod/drivers/gpu/drm/
cp   graphics/include/drm/*.h      /tmp/drm-kmod/include/drm/
cp -R graphics/bochs               /tmp/drm-kmod/
make -C /tmp/drm-kmod/bochs SYSDIR=/usr/src/sys
```

---

## Part 4 — The port, staged

Each phase has a gate. Do not start the next phase until the gate passes; the
whole point of the staging is that a later failure is otherwise indistinguishable
from an earlier one that was never actually proven.

### Phase 0 — Gap analysis (before writing anything)

1. List the driver's helper dependencies.
2. For each, check whether drm-kmod **compiles** it (`grep` its Makefiles, not
   its tree) and whether the header is real or a stub (line count vs Linux).
3. Check the SPDX line of everything you would vendor (§7).
4. Compile-only build with `continue-on-error`, and have the CI step *print*
   missing headers, undeclared identifiers, incomplete types and undefined
   symbols. That output is the deliverable of this phase: the plan's estimate
   becomes a task list. `build.yml`'s "Summarize … build gaps" steps do exactly
   this.

**Gate:** a written list of gaps, each assigned to a layer from §3.

### Phase 1 — Vendor

- Vendor **unmodified** from the Linux tag matching drm-kmod's branch
  (6.12-lts → `v6.12`). Do not vendor an older snapshot: an abandoned upstream
  PR based on Linux 5.5 called `drm_fbdev_generic_setup()`, which no longer
  exists.
- Add FreeBSD changes as `#ifdef __FreeBSD__` deltas **with a comment saying
  why**, so the file stays diffable against upstream.
- To exclude a function drm-kmod already provides, wrap it in
  `#ifndef __FreeBSD__` rather than deleting it — the diff stays readable and
  the reason stays attached.
- Watch for **shadowing**: linuxkpi's headers win the include search. A
  supplementary `video/vga.h` shadowed FreeBSD's real one; the fix was to
  `#ifndef`-supplement the three missing macros *in the driver*, not to add a
  header.
- Put `-I` paths for vendored headers **after** the linuxkpi paths, so they can
  only ever be found, never shadow.

**Gate:** `git diff` against the upstream tag is readable and every hunk has a
reason attached.

### Phase 2 — Compile

Expect these classes of gap, all seen:

| gap | resolution |
|---|---|
| `pdev->resource[N].flags` | LinuxKPI's `struct pci_dev` has no `resource[]`; use `pci_resource_flags()` |
| `request_region()` for legacy ioports | absent from LinuxKPI — refuse the device rather than driving unclaimed ports |
| `sysctl___hw_<drv>` undeclared | `SYSCTL_NODE` must be in the same TU as `module_param_named()` (§4.3) |
| missing `devm_`/`pcim_` wrappers | build from the primitive + `devm_add_action_or_reset()` |
| no `<linux/spinlock_types.h>` | `spinlock_t` lives in `spinlock.h` |
| no `vzalloc_node` | use `__vmalloc_node` |
| no `gen_pool` at all | vendor `lib/genalloc.c` |
| `-Werror` on void-pointer arith / printk modifiers | `CWARNFLAGS += -Wno-pointer-arith -Wno-format -Wno-cast-qual`, the same set every drm-kmod driver applies |

> **Watch return conventions when shimming.** linuxkpi's `pci_iomap_range()`
> returns `NULL` on failure; Linux's `pcim_iomap_range()` returns an `ERR_PTR`.
> Callers test with `IS_ERR()`, so a naive shim sails past the check and faults
> on first access. Convert with `IOMEM_ERR_PTR()`.

**Gate:** a `.ko` exists.

### Phase 3 — Make it load and bind

Every item here produces either `kldload: Exec format error` or a driver that
loads and silently never binds.

- **`.name = "drmn"`.** LinuxKPI routes PCI registration by driver *name*:

  ```c
  pdrv->isdrm = strcmp(pdrv->name, "drmn") == 0;
  dc = pdrv->isdrm ? devclass_create("vgapci") : devclass_find("pci");
  ```

  Any other name registers on the plain `pci` devclass and **never probes** —
  the module loads, sits resident, and nothing happens.

- **Use `LKPI_DRIVER_MODULE`, not `drm_module_pci_driver()`.** The latter emits
  only SYSINITs and never declares a FreeBSD module, so the `.ko` carries
  dependency metadata for a module that does not exist → ENOEXEC. It also
  cannot expand: linuxkpi's `module_driver()` takes three arguments, Linux's is
  variadic and the DRM macro passes four.

- **`SYSCTL_NODE` in the same TU as `module_param_named()`.** linuxkpi's
  `moduleparam.h` expands tunables wherever they are declared. The node in the
  companion glue file gives a duplicate symbol at link
  (`sysctl___hw_<driver>`); nowhere gives an undefined one.

- **`MODULE_DEPEND` depth-1** and **`EXPORT_SYMS=YES`**, as in §2.2.

**Gate:** `kextload` succeeds *and* the device node appears.

### Phase 4 — Package and prove symbols resolve

A `.ko` links with undefined symbols dangling. It can compile, package and pass
every static check while being dead on arrival.

```sh
tools/check-kext-symbols.py <kernel-elf> kexts/
```

It asserts every undefined symbol is satisfied by the kernel or a peer kext, and
fails with the symbol name instead of an errno. It exists because adding the
shadow-plane helpers produced a kext that built clean, packaged clean, validated
clean, and then bricked the graphics stack at boot — `IOGraphicsExtras` failed
to load and `BochsGraphics` went down with it.

Two symbol classes are resolved per-module by the kernel linker and are
undefined in every `.ko` by construction; the checker whitelists them:
`__start_set_*` / `__stop_set_*` (linker sets) and `__this_linker_file`.

**Gate:** the symbol checker passes for the whole kext set together.

### Phase 5 — Device memory: the fictitious range

**If the driver's buffers live in VRAM, register the aperture, or X will hang.**

TTM hands raw device-BAR pfns to `lkpi_vmf_insert_pfn_prot_locked()` for any
iomem-resident BO — which every scanout buffer becomes the moment `SETCRTC`
pins it. That function resolves the pfn with `PHYS_TO_VM_PAGE()` and then
requires a **managed, unbusied** `vm_page`. Device memory has none unless the
range was registered:

```c
vm_phys_fictitious_reg_range(vram_base, vram_base + vram_size,
    VM_MEMATTR_WRITE_COMBINING);
```

`vm_phys_fictitious_init_range()` supplies the page, explicitly clearing
`VPO_UNMANAGED` and setting `busy_lock = VPB_UNBUSIED` — exactly the two
properties the KPI asserts. amdgpu, radeon and i915 all do this through
drm-kmod's `register_fictitious_range()`; `drm_gem_vram_helper` does not exist
upstream at all, which is why the omission went unnoticed here.

Pair it with `vm_phys_fictitious_unreg_range()` on teardown **and on every init
failure path** — a second `reg_range()` over an overlapping span returns
`EINVAL`, so a leaked registration breaks `kldunload`/`kldload` and silently
reintroduces the hang.

Symptoms when missing, both from the same cause:

| | manifestation |
|---|---|
| `PHYS_TO_VM_PAGE()` returns NULL | `VM_FAULT_SIGBUS`, laundered by TTM into `VM_FAULT_NOPAGE`; `linux_cdev_pager_populate()` **spins at 99 % CPU** |
| returns a bad page | thread **sleeps forever** in `vm_page_busy_acquire`, state `D`, CPU frozen |

Note that `R<` at 99 % and `D` at 0 % look like completely different bugs in
`ps`. They are the same bug.

**Gate:** the userland reproducer in §6 completes, and `startx` does too.

---

## Part 5 — Failures that look like success

| what you see | what it actually is |
|---|---|
| kext loads, nothing happens | `.name` is not `"drmn"` → registered on the `pci` devclass, never probes |
| `kldload: Exec format error` | no `DECLARE_MODULE` (used `drm_module_pci_driver()`), or an unresolved symbol |
| builds clean, bricks at boot | symbol undefined at load; only `check-kext-symbols.py` catches it at build time |
| CI green, screen black | a serial-console boot test cannot see the screen. `console=comconsole` proved `card0` existed for weeks while the display was black |
| CI green, nothing tested | the stage printed `SKIP: VBoxGraphics.kext not in this image` — the injection list was hardcoded. **A test that skips is not a test that passes.** |
| PR green, driver not built | check the CI `paths` filter. PRs touching only `graphics/` were not built at all until this was fixed |
| `kldstat` match passes by luck | `kldstat` lists the *bundle* binary (`VBoxGraphics`), not the KMOD name (`vboxvideo`). The bochs check passes only because `grep -i bochs` matches `BochsGraphics` |
| reproducer passes, desktop hangs | test the real workload. A minimal reproducer and `startx` failed *differently* here — sleep vs spin |
| reproducer passes, tests nothing | it must be the only DRM master, or `SETCRTC` returns `EPERM` and it silently passes |

---

## Part 6 — Debugging method that worked

1. **Write a minimal userland reproducer.** ~220 lines of ioctls
   (`CREATE_DUMB` → `ADDFB` → `SETCRTC` → `MAP_DUMB` → `mmap` → touch) beat
   booting a desktop: deterministic, seconds, unambiguous.
2. **Bisect the trigger by elimination.** Plain mmap passed. Two live mappings
   passed. Only after `SETCRTC` did it fail — which identified *pinning into
   VRAM* as the trigger and falsified two plausible theories.
3. **`procstat -kk <pid>`** for the kernel stack; `ps -o stat,time` to tell
   sleep (`D`, frozen) from spin (`R<`, climbing).
4. **Instrument rather than infer.** Four lines printing what
   `PHYS_TO_VM_PAGE()` actually returned settled a question two rounds of source
   reading had got wrong.
5. **State predictions so they can fail.** "If it's an array alias, a 2 GB guest
   will SIGBUS instead of hanging" — it hung, killing the theory cheaply.

**Iteration loop.** CI is ~25 min. Build locally instead: the toolchain
container (`ghcr.io/nextbsd-redux/nextbsd-kernel-toolchain:amd64-latest`) plus
the kernel obj from nextbsd-kernel's `continuous` release reproduces the CI
build in ~5 min. Check the kernel-obj timestamp matches the test VM's
`uname -r`, or the kext will not be KBI-compatible.

---

## Part 7 — Licensing

Vendored files keep their upstream SPDX line; there is **no** single licence
across `graphics/` and no invariant that there should be. Check the SPDX line
before vendoring — `drm_gem_shmem_helper.c`, `tiny/simpledrm.c`, the whole
`sysfb/` family and `lib/genalloc.c` are GPL-2.0-**only**, not -or-later.

Two consequences, stated plainly:

- **For shipping, it changes nothing.** The combined `.ko` is conveyed under
  GPL-2.0 either way, because it is vendored Linux; corresponding source is
  public; nothing here is GPLv3.
- **For upstreaming, it decides one thing.** FreeBSD base will not take GPL code
  into `sys/`, so a GPL-2.0-only helper can never go there. The virtio shim is
  deliberately BSD-2-Clause for exactly that reason: it is the piece that
  plausibly belongs in base, and keeping it clean costs nothing today.

Crossing that line is a project decision, not a technical one.

---

## Part 8 — Worked example: bochs, end to end

The reference port. ~740 LOC, pure MMIO, no command FIFO, and it binds qemu's
**default** `-vga std` device, so it device-matches in CI with no qemu
reconfiguration.

**Vendored:** `drivers/gpu/drm/tiny/bochs.c` from Linux v6.12, unmodified except
for `#ifdef __FreeBSD__` deltas.

**Delta 1 — supplement, don't shadow:**

```c
/*
 * FreeBSD's linuxkpi ships a 19-line video/vga.h carrying VGA_MIS_W, VGA_SEQ_*,
 * VGA_MIS_R and the framebuffer constants -- but not these three, which bochs
 * uses on its display-blank path. It wins the include search over anything we
 * could add, so supplement rather than shadow it.
 */
#ifndef VGA_ATT_W
#define VGA_ATT_W	0x3C0
#endif
```

**Delta 2 — the sysctl node, in this TU because the params are:**

```c
SYSCTL_NODE(_hw, OID_AUTO, bochs, CTLFLAG_RW | CTLFLAG_MPSAFE, 0,
    "bochs-drm parameters");
```

**Delta 3 — LinuxKPI has no `resource[]`:**

```c
#ifdef __FreeBSD__
	if (pci_resource_flags(pdev, 2) & IORESOURCE_MEM) {
#else
	if (pdev->resource[2].flags & IORESOURCE_MEM) {
#endif
```

**Delta 4 — refuse rather than fake it.** The legacy VBE ioport path needs
`request_region()`, which LinuxKPI does not have. Every device NextBSD targets
has the MMIO BAR, so the FreeBSD build returns `-ENODEV` rather than driving
ports it never claimed. *If a real ioport-only device ever matters, that wants a
`bus_alloc_resource(SYS_RES_IOPORT)` shim, not a stub.*

**Delta 5 — the driver name and the registration macro:**

```c
	.name = "drmn",		/* LinuxKPI expects this name to enable drm support */
...
LKPI_DRIVER_MODULE(bochs, bochs_drm_init, bochs_drm_exit);
```

**Glue** (`graphics/bochs/bochs_freebsd.c`) is nothing but the dependency graph —
note `drm_extra_helpers`, the edge *not* inherited from drm-kmod:

```c
MODULE_DEPEND(bochs, drmn, 2, 2, 2);
MODULE_DEPEND(bochs, ttm, 1, 1, 1);
MODULE_DEPEND(bochs, linuxkpi, 1, 1, 1);
MODULE_DEPEND(bochs, drm_extra_helpers, 1, 1, 1);
```

**Makefile** — `EXPORT_SYMS=YES`, `SRCDIR` into the vendored tree, `-I` order
with vendored headers last, and the drm-kmod warning set. Modelled on
drm-kmod's `i915/Makefile`, *not* `dummygfx/Makefile`: dummygfx is stale, absent
from `DEFAULT_KMODS` and `-include`s a `drm_os_config.h` that no longer exists —
which is exactly how the first attempt failed.

**Package:**

```sh
tools/gen-bochs-personalities.sh .../tiny/bochs.c \
    org.nextbsd.kext.bochsgraphics BochsGraphics > pers/BochsGraphics.iokitpersonalities

tools/ko2kext.sh -o kexts \
    -l org.nextbsd.kext.iographics -l org.nextbsd.kext.ttm \
    -p pers/BochsGraphics.iokitpersonalities \
    bochs.ko BochsGraphics org.nextbsd.kext.bochsgraphics
```

**Result:** shipping on amd64 — loads, binds `1234:1111`, drives the framebuffer
in the CI boot guest.

*Note: the header comment in `graphics/bochs/Makefile` still says the glue works
via `drm_module_pci_driver()`. The source no longer does — it uses
`LKPI_DRIVER_MODULE` for the reasons in §4.3. The comment is stale and worth
fixing.*

---

## Part 9 — Checklist for a new driver

**Before writing code**
- [ ] Helper dependencies listed; each checked against what drm-kmod *builds*
- [ ] Stub headers identified (line count vs Linux)
- [ ] SPDX lines checked; GPL-2.0-only pieces flagged
- [ ] Compile-only CI step added, gaps printed

**Vendoring**
- [ ] Sources from the Linux tag matching drm-kmod's branch
- [ ] Every delta is `#ifdef __FreeBSD__` with a reason
- [ ] Vendored `-I` paths come after linuxkpi's

**Loading**
- [ ] `.name = "drmn"`
- [ ] `LKPI_DRIVER_MODULE`
- [ ] `SYSCTL_NODE` in the params' TU
- [ ] `MODULE_DEPEND` for every module used *directly*
- [ ] `EXPORT_SYMS=YES` if anything links against it

**Packaging**
- [ ] Personalities generated from the driver's own id table, with an assertion
- [ ] `OSBundleLibraries` mirrors `MODULE_DEPEND`
- [ ] `check-kext-symbols.py` passes over the whole set

**Runtime**
- [ ] VRAM aperture registered, and unregistered on *every* failure path
- [ ] Userland reproducer passes as sole DRM master
- [ ] `startx` passes — separately
- [ ] Framebuffer verified by content (`screendump` + colour count), not by the
      existence of `card0`
- [ ] The test asserts on the *bundle* name and the *KMOD* name deliberately
- [ ] CI `paths` filter includes the new directory

---

## Appendix — repository map

```
graphics/
  drivers/gpu/drm/     Linux v6.12 sources; helpers verbatim, drivers carry
                       #ifdef __FreeBSD__ deltas
  include/drm/         their headers, verbatim
  include/linux/       LinuxKPI additions (virtio*.h) — ours, not vendored
  include/uapi/        Linux uapi headers, verbatim
  drm_extra_helpers/   module: simple-KMS, VRAM GEM, shadow planes
  drm_shmem_helpers/   module: shmem GEM + fbdev-over-shmem
  linuxkpi_virtio/     module: the LinuxKPI virtio shim
  bochs/ vboxvideo/ virtio_gpu_drm/    driver modules: Makefile + kld glue
tools/
  ko2kext.sh                  .ko -> .kext
  gen-*-personalities.sh      device-id match tables, parsed from the drivers
  check-kext-symbols.py       the load-time gate, run at build time
tests/
  kext-boot-test.sh           boots the image under qemu/UEFI and asserts
  personalities-selftest.sh
.claude/skills/porting-linux-drivers-to-kexts/SKILL.md
```

The helpers are split across two modules rather than one because
`drm_extra_helpers` is load-bearing: the boot test requires
`IOGraphicsExtras.kext`, since `BochsGraphics` resolves through it. Adding
unproven code to it would let a compile error in a new helper take down a driver
that already works.
