# System Configuration

This section documents the foundational configurations that ensure a stable, performant, and reproducible Arch Linux environment. It encompasses package management, shell customization, environment variables, kernel installation, and bootloader setup.

## Table of Contents

1. [AUR helper and makepkg configuration](#aur-helper-makepkg)
2. [Package manager configuration](#package-manager)
3. [Cache hooks](#cache-hooks)
4. [RAM compressed block device configuration](#zram)
4. [Additional kernel installation](#kernel)
5. [Shell and prompt configuration](#shell)

---
<a name="aur-helper-makepkg"></a>
## 1. AUR helper and makepkg configuration

### 1.1. AUR helper: `yay`

The initial installation of Yay can be done by cloning the PKGBUILD and
building with makepkg:

We make sure we have the `base-devel` package group installed.

```sh
# sudo pacman -S --needed git base-devel
# git clone https://aur.archlinux.org/yay.git
# cd yay
# makepkg -si
```

### 1.2. Makepkg optimization

The `makepkg` build system allows configuration for faster and leaner package builds. These optimizations are particularly beneficial on personal systems where build-time performance is prioritized over extensive debugging or maximum binary optimization.

#### 1.2.1. Parallel compilation

The [make](https://archlinux.org/packages/?name=make) build system uses the MAKEFLAGS environment variable to specify additional options for make. The variable can also be set in the `/etc/makepkg.conf` file.

Users with multi-core/multi-processor systems can specify the number of jobs to run simultaneously. This can be accomplished with the use of [nproc(1)](https://man.archlinux.org/man/nproc.1) to determine the number of available processors. To automatically set the number of parallel jobs according to the number of available processors, add to `/etc/makepkg.conf`:

```ini
MAKEFLAGS="--jobs=$(nproc)"
```

#### 1.2.2. Disable debug packages and LTO

[Commit 90bf367e](https://gitlab.archlinux.org/archlinux/packaging/packages/pacman/-/commit/90bf367e61b4f77f8351d0412be3d0c4ddadb85a) included in [pacman 6.0.2-9 from Feburary 2024](https://gitlab.archlinux.org/archlinux/packaging/packages/pacman/-/blob/6.0.2-9/makepkg.conf?ref_type=tags) enabled the debug and lto options by default.

Building debug packages enables the official repositories to provide more tools to troubleshoot issues for users, but it is not required when building packages on your own and slows down the build process.

[Link-time optimization](https://en.wikipedia.org/wiki/Link-time_optimization) produces more optimized binaries but greatly lengthens the build process, which might not be a desired tradeoff.

To disable those options, add a `!` character directly in front of them in the `OPTIONS=()` array in `/etc/makepkg.conf`:

```ini
OPTIONS=(...!debug !lto...).
```

---
<a name="package-manager"></a>
## 2. Package manager configuration

### 2.1. Pacman utilities

The `pacman-contrib` package provides a collection of supplementary tools and scripts that enhance the functionality of `pacman`, Arch Linux's package manager. These utilities assist in tasks such as cache management, configuration file handling, repository analysis, and more.

### 2.2. Downgrading packages

The `downgrade`<sup>AUR</sup> package is a bash script to downgrade one (or multiple) packages by using the pacman cache or the [Arch Linux Archive](https://wiki.archlinux.org/title/Arch_Linux_Archive).

### 2.3. Parallel downloads

Since [pacman 7.0.0.r6.gc685ae6-2](https://gitlab.archlinux.org/archlinux/packaging/packages/pacman/-/commit/e151844c10fab9f8ea070f9cb24a63675298303c) the number of packages being downloaded in parallel (at the same time) is set with `ParallelDownloads` under `[options]` in `/etc/pacman.conf` to default value `5`. If the option is unset, packages will be downloaded sequentially.

```ini
[options]
ParallelDownloads = 5
```

### 2.4. Enabling the multilib repository

The multilib repository provides 32-bit libraries, which are necessary for running certain applications like Steam and Wine on a 64-bit Arch Linux system. By default, this repository is disabled. To enable the multilib repository uncomment the following lines in `/etc/pacman.conf`:

```ini
[multilib]
Include = /etc/pacman.d/mirrorlist
```

---
<a name="cache-hooks"></a>
## 3. Cache hooks

Pacman stores its downloaded packages in `/var/cache/pacman/pkg/` and does not remove the old or uninstalled versions automatically. This has some advantages:

It allows to [downgrade](https://wiki.archlinux.org/title/Downgrade) a package without the need to retrieve the previous version through other means, such as the [Arch Linux Archive](https://wiki.archlinux.org/title/Arch_Linux_Archive).
A package that has been uninstalled can easily be reinstalled directly from the cache directory, not requiring a new download from the repository.
However, it is necessary to deliberately clean up the cache periodically to prevent the directory to grow indefinitely in size.

The [paccache(8)](https://man.archlinux.org/man/paccache.8) script, provided within the [pacman-contrib](https://archlinux.org/packages/?name=pacman-contrib) package, deletes all cached versions of installed and uninstalled packages, except for the most recent three, by default:

```sh
# paccache -r
```

You can also define how many recent versions you want to keep. To retain only one past version use:

```sh
# paccache -rk1
```

Add the -u/--uninstalled switch to limit the action of paccache to uninstalled packages. For example to remove all cached versions of uninstalled packages, use the following:

```sh
# paccache -ruk0
```

See `paccache -h` for more options.

> **Tip:** You can create a [hook](https://wiki.archlinux.org/title/Pacman#Hooks) to run this automatically after every pacman transaction, alternatively, install [paccache-hook<sup>AUR</sup>](https://aur.archlinux.org/packages/paccache-hook/) and [yaycache-hook<sup>AUR</sup>](https://aur.archlinux.org/packages/yaycache-hook/).

### 3.1. Pacman cache hook

The `paccache-hook`<sup>AUR</sup> package provides a configurable pacman hook that automatically cleans the package cache after transactions. It utilizes the `paccache` utility from `pacman-contrib` to remove old package versions, helping to conserve disk space.

The configuration is stored in `/etc/paccache-hook.conf`.

### 3.2. AUR helper (`yay`) cache hook

For users of the `yay` AUR helper, `yaycache-hook`<sup>AUR</sup> offers similar functionality, automatically cleaning the `yay` cache post-transactions.

The configuration is stored in `/etc/yaycache-hook.conf`.

---
<a name="zram"></a>
## 4. RAM compressed block device configuration



---
<a name="kernel"></a>
## 5. Additional kernel installation and boot parameters



---

