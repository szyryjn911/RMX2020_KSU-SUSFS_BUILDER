# Kernel Build Workflow

One GitHub Actions workflow that builds an Android kernel and hands you a flashable AnyKernel3 zip. No local setup, no 40 GB of toolchains on your disk. Point it at a kernel source, pick a few options, hit run, grab the zip when it's done.

It started as two separate workflows (one for old kernels, one for new ones) and I got tired of keeping both in sync, so now it's one file with a switch.

## How to use it

1. Go to the **Actions** tab, pick **Compile Kernel**.
2. Press **Run workflow** and fill in the inputs below.
3. Wait. When it's green, open the run page and download the zip from **Artifacts** at the bottom.

## Inputs

| Input | What it is |
|---|---|
| `android_range` | `A10~13` or `A13~17`. Decides which toolchain gets used (see below). |
| `kernel_source` | Git URL of the kernel source. |
| `kernel_branch` | Branch to build. |
| `defconfig_name` | Name of the defconfig, e.g. `RMX2020_defconfig`. It has to live in `arch/arm64/configs/`. |
| `device_codename` | Used for the zip name, e.g. `RMX2020`. |
| `kernel_type` | `KSU` or `NON-KSU`. |
| `susfs` | `true` or `false`. Only makes sense with `KSU`. |
| `nomount` | `true` or `false`. Builds [NoMount](https://github.com/maxsteeel/nomount) into the kernel. Works with or without KSU. |

## The two Android ranges

**A10~13** is for the older kernels. It uses the same setup I used before: an AOSP clang (r7612306), linaro gcc 4.9 for aarch64 and arm32, and Python 2.7 built from source because some old kernel scripts still want it. That Python build adds a few minutes to every run. Not pretty, but it works.

**A13~17** downloads the latest [Neutron Clang](https://github.com/Neutron-Toolchains/clang-build-catalogue) every time. The workflow reads the newest tag from the catalogue, downloads that build and checks its sha256 before using it. You don't pin a version, you always get whatever is newest. The build is done with `LLVM=1` and `LLVM_IAS=1`.

## KSU and SUSFS

With `kernel_type = KSU` the workflow clones [szyryjn911/sKernelSU](https://github.com/szyryjn911/sKernelSU) (`master` branch) into the kernel tree, links it into `drivers/kernelsu`, hooks it into `drivers/Makefile` and `drivers/Kconfig`, and turns on `CONFIG_KSU`. That's the same thing sKernelSU's own `setup.sh` does, just done directly so the repo URL isn't tied to the script.

`NON-KSU` skips all of that.

### SUSFS patches

SUSFS isn't bundled. If `susfs = true`, the workflow applies a patch from this repo's `patches/` folder, picked by the Android range you chose:

```
patches/susfs-A10~13.patch
patches/susfs-A13~17.patch
```

Same names, exactly, or it won't find them. A few things about how it behaves:

- If the patch file is missing, the run stops right at the start with a clear error, not after 20 minutes of downloading.
- The patch is applied with `patch -p1` from the kernel root. It does a dry run first so you never end up with a half-patched tree.
- After `make defconfig` it checks that `CONFIG_KSU_SUSFS=y` actually made it into `.config`. Kconfig silently drops options with unmet dependencies, so this check saves you from a "SUSFS build" that has no SUSFS in it.
- The list of SUSFS sub-options that get enabled is in the **Compile Kernel** step (`SUSFS_CONFIGS`). If your patch doesn't have one of them, remove it from that list.

### NoMount

With `nomount = true` the workflow runs NoMount's own `kernel/setup.sh` (dev branch) at the kernel root. It clones the NoMount repo, links it into `fs/nomount` and hooks it into `fs/Makefile` and `fs/Kconfig`. Then `CONFIG_NOMOUNT=y` goes into the defconfig and the build checks that it actually stuck.

It's applied after the SUSFS patch on purpose, because the setup script appends to `fs/Makefile` and `fs/Kconfig` and that could break a patch that touches the same files.

On the device you still need the NoMount metamodule to use it, see the NoMount README.

### Defconfig cleanup

Before adding anything, the workflow strips old `CONFIG_KSU`, `CONFIG_KSU_TAMPER_SYSCALL_TABLE`, `CONFIG_KSU_SUSFS*` and `CONFIG_NOMOUNT` lines from the defconfig. If you regenerate the defconfig from a KSU/SUSFS build and commit it, those lines get baked in, and a later `susfs = false` run would otherwise still build with SUSFS. Other KSU options (like `CONFIG_KSU_DEBUG`) are left alone.

## Output

The build is **not** published as a GitHub Release. It goes to workflow artifacts:

- the flashable zip, uploaded as-is (no zip inside a zip),
- a second artifact with the raw images (`Image`, `Image.gz`, `dtbo.img`, whatever the build produced), if you want them.

GitHub's normal artifact retention applies, so download what you want to keep.

Zip names look like this:

```
Shinigami_RMX2020_4.14.357_sKernelSU-SuSFS_A13-17_20261220-1833.zip
```

That's kernel name (from `CONFIG_LOCALVERSION`, if set), device, kernel version, KSU/SUSFS tag, Android range and the IST build time. The run summary also shows the toolchain version, the sKernelSU commit and the zip's sha256.

The zip is packed from `szyryjn911/AnyKernel3`, branch `RMX2020`. That's set in the `AK_REPO` and `AK_BRANCH` lines at the top of the workflow, change them there if you need a different device.

## Layout

```
.github/workflows/Kernel-Build.yml   the workflow
patches/                             susfs-A10~13.patch, susfs-A13~17.patch
LICENSE
README.md
```

## Things to know

- arm64 only.
- Neutron Clang is very new. An old 4.14 kernel on it can throw warnings or errors that clang 7 never cared about. If an A13~17 build of an old kernel fails, try `A10~13` first before digging into the source.
- No ccache, so every run is a full build.
- Nothing here is tested on every kernel out there. If a build breaks, the Actions log is usually pretty clear about why.

## Credits

- [Neutron Toolchains](https://github.com/Neutron-Toolchains) for Neutron Clang
- [SpiceOS-Beta](https://github.com/SpiceOS-Beta) (AOSP clang r7612306), [sukrut-kelkar](https://github.com/sukrut-kelkar) and [chenxiaoqun](https://github.com/chenxiaoqun) (gcc toolchains)
- [osm0sis](https://github.com/osm0sis/AnyKernel3) for AnyKernel3
- [tiann/KernelSU](https://github.com/tiann/KernelSU) and the [sKernelSU](https://github.com/doubledashdot/sKernelSU) work this fork builds on
- [pierotofy/set-swap-space](https://github.com/pierotofy/set-swap-space) for the swap step

## License

MIT, see [LICENSE](LICENSE). That covers the workflow and the files in this repo only. The kernel sources, KernelSU, SUSFS patches and toolchains you build with keep their own licenses.
