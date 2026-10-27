# Writing a native kext

**Status:** working reference
**Audience:** developers writing a new kernel extension for NextBSD
**Scope:** what a kext is, the smallest one that loads, how kexts depend on each
other, and how to write a native device driver that binds real hardware.

NextBSD kexts are our own thing. The bundle format, the loader, the
match-and-bind path and the tooling in `tools/` belong to this project. This page
is the on-ramp: read it top to bottom and you will have written, packaged,
loaded and unloaded a kext. Porting an existing Linux driver is a separate job
that builds on this one — see
[Porting a Linux driver](Porting-a-Linux-driver).

Everything here is verifiable in the tree: `tools/ko2kext.sh`,
`tools/gen-*-personalities.sh`, `tools/check-kext-symbols.py`,
`tests/kext-boot-test.sh`.

---

## Part 1 — What a kernel extension is

### 1.1 It is a kernel module in an Apple bundle

NextBSD does not have a second kernel-module format. A kext is a **directory**
that wraps an ordinary NextBSD kernel module (`.ko`) together with metadata the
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

The converter is [`tools/ko2kext.sh`](https://github.com/nextbsd/nextbsd-kernel-extensions-graphics/blob/main/tools/ko2kext.sh).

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
"bound" are different claims, and `kldstat` only proves the first one — which
is why Part 6 asserts them separately.

### 1.4 The match word

`IOPCIPrimaryMatch` entries are `device << 16 | vendor`, as a hex string:

```
1234:1111  ->  0x11111234     qemu stdvga / -device bochs-display
4321:1111  ->  0x11114321     Simics
80ee:beef  ->  0xbeef80ee     VirtualBox
```

Personalities are **generated from the driver's own id table**, never
hand-written. Part 5 shows the block and why it is generated.

---

## Part 2 — The smallest possible kext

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
   a module — see [Porting a Linux driver](Porting-a-Linux-driver), Phase 3.
2. **`MOD_LOAD` returning non-zero aborts the load.** Every resource acquired
   before the failing step has to be released on that path. Part 4.3 shows the
   unwind idiom.
3. **The `moduledata_t` name is the KMOD name**, not the bundle name.
   `kldstat` shows the *bundle* binary (`BochsGraphics`), `kldstat -v` shows the
   module inside it (`bochs`). Grepping for the wrong one is how a test passes
   by luck.
4. **`SI_SUB_DRIVERS` / `SI_ORDER_MIDDLE`** is the ordinary driver slot — where
   in kernel startup this module's event handler runs. Order matters against
   console drivers in particular; see the note in Part 4.5.

---

## Part 3 — Dependencies between kexts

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

---

## Part 4 — A native device driver

The hello module has no hardware. A driver that binds a device needs three more
things: a **probe** that says whether it recognises the device, an **attach**
that claims its resources, and a **detach** that gives them all back. This is
newbus, and it is the shape every native NextBSD driver has.

### 4.1 The identification table

Declare the devices once, in a table, and derive everything else from it — the
probe, the PNP metadata `devmatch` uses, and (Part 5) the kext's match table.
Hand-maintaining those three separately is how they drift.

```c
struct foo_ident {
	uint16_t	 vendor;
	uint16_t	 device;
	const char	*desc;
};

static const struct foo_ident foo_ids[] = {
	{ 0x1af4, 0x1050, "Foo example device" },
};
```

### 4.2 Softc and probe

The **softc** is the driver's per-device state. Newbus allocates and zeroes it
for you — you declare its size in the `driver_t` and never allocate it yourself.

```c
struct foo_softc {
	device_t	 sc_dev;
	struct resource	*sc_mem;	/* MMIO BAR */
	struct resource	*sc_irq;
	void		*sc_ih;		/* interrupt cookie */
	int		 sc_mem_rid;
	int		 sc_irq_rid;
};

static int
foo_probe(device_t dev)
{
	const struct foo_ident *id;
	size_t i;

	for (i = 0; i < nitems(foo_ids); i++) {
		id = &foo_ids[i];
		if (pci_get_vendor(dev) == id->vendor &&
		    pci_get_device(dev) == id->device) {
			device_set_desc(dev, id->desc);
			return (BUS_PROBE_DEFAULT);
		}
	}

	return (ENXIO);
}
```

`probe` must be side-effect free — it can be called for devices another driver
ends up winning. Return `ENXIO` for "not mine"; return a **priority** otherwise:

| return | meaning |
|---|---|
| `BUS_PROBE_SPECIFIC` | nothing may override this |
| `BUS_PROBE_VENDOR` | vendor driver, beats a generic one |
| `BUS_PROBE_DEFAULT` | the normal answer |
| `BUS_PROBE_GENERIC` | generic driver, yields to anything more specific |
| `BUS_PROBE_LOW_PRIORITY` | last resort |

Probe priority is how two drivers for one device are arbitrated. Getting it
wrong does not error — the other driver just wins, silently.

### 4.3 Attach

Attach claims resources in order and **must unwind cleanly if any step fails**.
The idiom below routes every failure through `detach`, which is safe because
detach only releases what is non-NULL and the softc arrived zeroed.

```c
static int
foo_attach(device_t dev)
{
	struct foo_softc *sc = device_get_softc(dev);
	int error;

	sc->sc_dev = dev;

	pci_enable_busmaster(dev);

	sc->sc_mem_rid = PCIR_BAR(0);
	sc->sc_mem = bus_alloc_resource_any(dev, SYS_RES_MEMORY,
	    &sc->sc_mem_rid, RF_ACTIVE);
	if (sc->sc_mem == NULL) {
		device_printf(dev, "cannot allocate BAR0\n");
		error = ENXIO;
		goto fail;
	}

	sc->sc_irq_rid = 0;
	sc->sc_irq = bus_alloc_resource_any(dev, SYS_RES_IRQ,
	    &sc->sc_irq_rid, RF_ACTIVE | RF_SHAREABLE);
	if (sc->sc_irq == NULL) {
		device_printf(dev, "cannot allocate IRQ\n");
		error = ENXIO;
		goto fail;
	}

	error = bus_setup_intr(dev, sc->sc_irq, INTR_TYPE_MISC | INTR_MPSAFE,
	    NULL, foo_intr, sc, &sc->sc_ih);
	if (error != 0) {
		device_printf(dev, "cannot set up interrupt\n");
		goto fail;
	}

	device_printf(dev, "attached, BAR0 at %#jx\n",
	    (uintmax_t)rman_get_start(sc->sc_mem));

	return (0);

fail:
	foo_detach(dev);
	return (error);
}
```

Register access goes through the resource, never through a raw pointer:

```c
static void
foo_intr(void *arg)
{
	struct foo_softc *sc = arg;
	uint32_t status;

	status = bus_read_4(sc->sc_mem, FOO_REG_ISR);
	if (status == 0)
		return;				/* not ours — shared IRQ */

	bus_write_4(sc->sc_mem, FOO_REG_ISR, status);	/* ack */
}
```

### 4.4 Detach

Release in the reverse order of acquisition, and tear the interrupt down
**before** releasing the IRQ resource — the handler can still be running until
`bus_teardown_intr()` returns.

```c
static int
foo_detach(device_t dev)
{
	struct foo_softc *sc = device_get_softc(dev);

	if (sc->sc_ih != NULL) {
		bus_teardown_intr(dev, sc->sc_irq, sc->sc_ih);
		sc->sc_ih = NULL;
	}
	if (sc->sc_irq != NULL) {
		bus_release_resource(dev, SYS_RES_IRQ, sc->sc_irq_rid,
		    sc->sc_irq);
		sc->sc_irq = NULL;
	}
	if (sc->sc_mem != NULL) {
		bus_release_resource(dev, SYS_RES_MEMORY, sc->sc_mem_rid,
		    sc->sc_mem);
		sc->sc_mem = NULL;
	}

	return (0);
}
```

A driver that cannot detach cleanly cannot be unloaded, and a kext you cannot
unload is a kext you have to reboot to iterate on. Detach is not optional
politeness — it is your edit-compile-test loop.

### 4.5 Declaring the driver

```c
static device_method_t foo_methods[] = {
	DEVMETHOD(device_probe,		foo_probe),
	DEVMETHOD(device_attach,	foo_attach),
	DEVMETHOD(device_detach,	foo_detach),

	DEVMETHOD_END
};

static driver_t foo_driver = {
	"foo",
	foo_methods,
	sizeof(struct foo_softc)
};

DRIVER_MODULE(foo, pci, foo_driver, NULL, NULL);
MODULE_PNP_INFO("U16:vendor;U16:device;D:#", pci, foo, foo_ids,
    nitems(foo_ids));
MODULE_VERSION(foo, 1);
```

`DRIVER_MODULE` replaces the `DECLARE_MODULE` from Part 2 — it declares the
module *and* attaches the driver to the named parent bus (`pci` here). The
parent bus name is the second argument and it is a string match: attach to the
wrong bus and the driver loads and never probes.

`MODULE_PNP_INFO` emits the metadata `devmatch` reads to autoload a module by
device identity. The field names in the format string must match the struct
member names, and the table is the same `foo_ids[]` the probe walks.

> **Two drivers must not claim one PNP identity.** It is a coin flip over which
> one binds. When a driver in the base kernel already owns a name, take a
> different one — `virtio_gpu_drm` exists precisely because base already owns
> `virtio_gpu`.

> **Prefer loadable-only over a kernel-config entry** for anything that competes
> with a working driver. Compiling base's `virtio_gpu` into a kernel registers
> it at `VD_PRIORITY_GENERIC+10` against `efifb`'s `+1` — merely *having* it
> present displaces the console driver that works. As a kext it binds the same
> device only when it is loaded.

### 4.6 Building it

```make
KMOD=	foo
SRCS=	foo.c device_if.h bus_if.h pci_if.h

.include <bsd.kmod.mk>
```

The `*_if.h` entries are the newbus interface headers, generated during the
build. Omitting them is a compile error that reads like a missing system header.

```sh
make SYSDIR=/usr/src/sys
```

---

## Part 5 — Device matching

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

**Generate this block, never hand-write it.** The `tools/gen-*-personalities.sh`
scripts parse a driver's own id table — `gen-bochs-personalities.sh` reads
`bochs_pci_tbl[]` — and then **assert** that a known id survived the parse. So a
driver bump that adds or drops a device is picked up for free, and a broken
parse fails the build instead of shipping an empty match table. Write one for
your driver; they are about 40 lines.

The same table therefore feeds three consumers: the probe in Part 4.2, the
`MODULE_PNP_INFO` in Part 4.5, and this match block. That is the point of
declaring it once.

---

## Part 6 — Packaging, symbols, and proof

### 6.1 Wrap it

```sh
tools/gen-foo-personalities.sh foo.c org.nextbsd.kext.foo Foo > pers/Foo.iokitpersonalities

tools/ko2kext.sh -o kexts \
    -l org.nextbsd.kext.somedep \
    -p pers/Foo.iokitpersonalities \
    foo.ko Foo org.nextbsd.kext.foo
```

`ko2kext.sh` also takes `-f <file-or-dir>` to bundle firmware under
`Contents/Resources/firmware`, where `firmware(9)` finds it. A directory is
copied in flat with symlinks dereferenced, so versioned blobs land under the
name the kernel asks for.

### 6.2 Prove the symbols resolve

A `.ko` links with undefined symbols dangling; they are resolved at load time
against the kernel and the modules already loaded. **A kext can compile,
package, and pass every static check while being dead on arrival.**

```sh
tools/check-kext-symbols.py <kernel-elf> kexts/
```

Every undefined symbol must be satisfied by the kernel or by another kext in the
same set. It fails with the symbol name instead of an errno. This is not
hypothetical: a helper module once built clean, packaged clean, validated clean,
and then bricked the graphics stack at boot because one symbol existed in source
and in no `.ko`.

Two symbol classes are undefined in every `.ko` by construction and are
whitelisted: `__start_set_*` / `__stop_set_*` (linker sets) and
`__this_linker_file`.

### 6.3 Prove it loads, binds, and works — separately

These are three claims, and passing one says nothing about the others.

```sh
kextload /System/Library/Extensions/Foo.kext     # loaded?
kextstat | grep Foo                              # resident?
dmesg | grep '^foo0'                             # attached?
kextunload /System/Library/Extensions/Foo.kext   # and back out again?
```

`tests/kext-boot-test.sh` does this under qemu/UEFI against a real image. Four
traps it exists to avoid:

- **A test that skips is not a test that passes.** A stage once reported green
  while printing `SKIP: VBoxGraphics.kext not in this image` — the injection
  list was hardcoded.
- **Match on the right name.** `kldstat` lists the *bundle* binary (`Foo`), not
  the KMOD name inside it (`foo`). One check here passes only by luck.
- **Assert on behaviour, not on a device node.** A serial-console test cannot
  see a screen; `card0` existed for weeks while the display was black.
- **Check the CI `paths` filter** covers your new directory, or your PRs are not
  built at all.

---

## Part 7 — Checklist

**Module**
- [ ] `DECLARE_MODULE` (plain module) or `DRIVER_MODULE` (driver) — without one,
      `kldload` fails with `ENOEXEC`
- [ ] `MODULE_VERSION`
- [ ] `MODULE_DEPEND` for every module used **directly** — lookup is depth-1
- [ ] `EXPORT_SYMS=YES` if anything links against it

**Driver**
- [ ] `probe` is side-effect free and returns a considered priority
- [ ] every `attach` failure path unwinds
- [ ] `detach` releases in reverse order, interrupt torn down first
- [ ] `MODULE_PNP_INFO` field names match the struct
- [ ] the name does not collide with a driver in the base kernel

**Bundle**
- [ ] personalities generated from the driver's own id table, with an assertion
      that a known id survived the parse
- [ ] `OSBundleLibraries` mirrors `MODULE_DEPEND`
- [ ] `check-kext-symbols.py` passes over the whole set together

**Proof**
- [ ] loads, binds, and unloads — asserted separately
- [ ] the test asserts on both the bundle name and the KMOD name deliberately
- [ ] CI `paths` filter includes the new directory

---

## Where to go next

Porting an existing Linux driver instead of writing one? Everything above still
applies — the vendored code still has to become a module that declares itself,
resolves its symbols, and binds. What changes is that you no longer control the
driver's source, and that a compat layer sits underneath it.
[Porting a Linux driver](Porting-a-Linux-driver) covers that case.
