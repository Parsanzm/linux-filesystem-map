# Linux Filesystem Hierarchy

**A practical map of Linux paths: what lives where, what changes, and where to look when something breaks.**

Linux doesn’t organize files by drive letters. One directory tree starts at `/`, and disks, network shares, and temporary filesystems attach to that tree at mount points. Once you know the landmarks, unfamiliar systems become much easier to navigate.

> **The short version:** `/etc` configures, `/usr` supplies most installed software, `/var` changes as the system runs, `/run` is temporary runtime state, `/home` belongs to users, and `/mnt` or `/media` are common places to attach other filesystems.

[![Filesystem map](https://img.shields.io/badge/guide-filesystem%20map-2563eb)](#the-map)
[![License](https://img.shields.io/badge/license-CC%20BY%204.0-16a34a)](https://creativecommons.org/licenses/by/4.0/)

## Table of contents

- [The map](#the-map)
- [Try it in 30 seconds](#try-it-in-30-seconds)
- [The directories](#the-directories)
- [The easy-to-miss details](#the-easy-to-miss-details)
- [Find the right place](#find-the-right-place)
- [Sources and further reading](#sources-and-further-reading)

## The map

```text
/
├── bin   essential commands (often linked into /usr/bin)
├── boot  files needed to start the machine
├── dev   device interfaces
├── etc   host-wide configuration
├── home  users' personal files
├── lib   essential libraries (often linked into /usr/lib)
├── media removable-media mount points
├── mnt   temporary/manual mount points
├── opt   optional third-party software
├── proc  kernel and process view (virtual)
├── root  root user's home directory
├── run   current-boot runtime state (virtual, usually tmpfs)
├── sbin  essential admin commands (often linked into /usr/sbin)
├── srv   data served by this machine
├── sys   devices and kernel controls (virtual)
├── tmp   short-lived temporary files
├── usr   most installed programs and read-only resources
└── var   changing data: logs, cache, queues, databases
```

This is a guide to common Linux conventions, not a promise that every machine has identical directories. Containers, embedded systems, and distributions can differ; many current systems merge `bin`, `sbin`, and `lib` into `usr` using symbolic links.

## Try it in 30 seconds

See the top-level paths and which filesystems are actually mounted there:

```sh
ls -la /
findmnt -T /var
```

Example output (device and filesystem vary):

```text
$ findmnt -T /var
TARGET SOURCE     FSTYPE OPTIONS
/      /dev/vda2  ext4   rw,relatime
```

`findmnt -T` answers “which mounted filesystem contains this path?” A directory can be a mount point—or simply an ordinary directory on the root filesystem.

## The directories

| Path | What to expect | Useful detail |
|---|---|---|
| `/` | The root of the entire directory tree | Not the same as `/root`, the administrator’s home. A separate filesystem mounted here must contain enough to boot and recover the system. |
| `/bin`, `/sbin` | User commands and system administration commands | Often symlinks to `/usr/bin` and `/usr/sbin` on merged-`usr` systems. Don’t assume they are separate directories or partitions. |
| `/boot` | Kernels, initramfs images, bootloader files | Sometimes its own partition. Full space here can prevent kernel updates even when `/` has plenty of room. |
| `/dev` | Device nodes such as `/dev/null`, disks, and terminals | Mostly created dynamically; names like `/dev/sda` can change. Identify disks by stable IDs or UUIDs before scripting. |
| `/etc` | Machine-wide configuration | Usually edited by admins, not applications’ ordinary data. Package upgrades may preserve local edits or leave `.dpkg-*` / `.rpm*` files to resolve. |
| `/home` | Personal files and per-user settings | Often a separate mount. A user’s dotfiles are here; system-wide settings are generally in `/etc`. |
| `/lib`, `/lib64` | Libraries and kernel modules needed by programs and the system | Commonly merged into `/usr/lib` or `/usr/lib64`. `/lib/modules/` is a useful landmark for installed kernel modules. |
| `/media` | Common desktop mount location for removable drives | Desktop environments often manage mounts here; exact names are not stable. |
| `/mnt` | Conventional place for an administrator’s temporary/manual mount | It is a convention, not a special filesystem. Mounting over a non-empty directory hides its existing contents until unmounted. |
| `/opt` | Optional, often vendor-packaged application trees | If software writes changing data here, the matching variable data convention is `/var/opt`. Package-manager installs often use `/usr` instead. |
| `/proc` | Live kernel and process information, such as `/proc/cpuinfo` | A virtual filesystem, not ordinary files on disk. `/proc/<PID>/` describes a process; entries can disappear as processes exit. |
| `/root` | Home directory for the root account | Kept under `/` so the administrator can still log in when `/home` is unavailable. It is not the filesystem root. |
| `/run` | Runtime files for this boot: sockets, PID/state files, service data | Usually a `tmpfs`; contents are cleared at reboot. `/var/run` is commonly a compatibility symlink to `/run`. Don’t store durable data here. |
| `/srv` | Data provided by services, such as web or file-serving content | Intended for service data; actual service defaults vary. Check the service configuration before placing files here. |
| `/sys` | Kernel’s device and subsystem view (sysfs) | Some entries are writable controls. A write can change live kernel/device behavior; don’t treat it like a regular settings folder. |
| `/tmp` | Temporary files, often cleaned automatically and sometimes at reboot | May be memory-backed and size-limited. Don’t assume it is private, persistent, or suitable for large files. Use `mktemp` for safely named scratch files. |
| `/usr` | Most installed commands, libraries, and shared read-only resources | Despite the name, it is not users’ home directory. Common landmarks: `/usr/bin`, `/usr/lib`, `/usr/share`, `/usr/local`. |
| `/var` | Data expected to change during normal operation | Logs, caches, spool/queues, and many databases live below it. A full `/var` can break logging, package updates, mail, or services while `/` still has free space. |

### A few useful subpaths

- `/usr/local`: software and files installed locally by the system administrator; package managers generally leave it alone.
- `/usr/share`: architecture-independent resources such as documentation, locale data, and icons.
- `/var/log`: logs. Use the system’s logging tools (for example, `journalctl`) as well as inspecting files; not every system stores all logs here.
- `/var/cache`: regenerable cached data. “Cache” does not always mean safe to delete while software is running.
- `/var/lib`: persistent state owned by applications and services—often databases or package-manager state. Don’t clean it as if it were a cache.
- `/var/tmp`: temporary files expected to survive longer than `/tmp` (often across reboots), though cleanup policies vary.
- `/etc/hostname`, `/etc/hosts`, `/etc/fstab`: familiar examples of host identity, local name mapping, and filesystem mount configuration. Network and service configuration can live elsewhere too.

## The easy-to-miss details

### A path is not a disk

`/home` looks like a directory, but it may be a separate disk, network share, encrypted volume, or just a directory on `/`. Check instead of guessing:

```sh
findmnt -T /home
```

Mounting a filesystem over an existing directory hides what was beneath it. Unmounting reveals the old contents again; it does not merge the two sets of files.

### `/usr` is not “optional user stuff”

`/usr` holds most of the installed operating system. `/usr/local` is the usual place for locally installed software, while `/home` holds users’ personal files. Many modern distributions also merge `/bin`, `/sbin`, and `/lib*` into `/usr`.

### `/run` and `/var` answer different questions

Ask “does this need to exist only while this boot is running?” That points toward `/run`. Ask “should this state remain on disk between reboots?” That often points toward `/var`. `/var` is not one giant log folder: `/var/lib` commonly contains critical persistent service state.

### “Delete temp files” is not a universal cleanup plan

Temporary does not mean disposable at any moment. Applications may be using files in `/tmp`; `/var/tmp` may be expected to persist; and deleting files from `/var/lib` can destroy service data. Find what is using space before removing anything:

```sh
df -hT                  # filesystem capacity and type
du -xhd1 /var 2>/dev/null | sort -h   # largest first-level directories on /var's filesystem
```

The `-x` keeps `du` from crossing into other mounted filesystems. Run it with suitable permissions to see protected directories.

### Linux has files that are not ordinary files

Directories such as `/proc` and `/sys` expose live kernel state. `/dev` exposes device interfaces. Sockets and pipes also appear in directory listings. A familiar path does not guarantee ordinary on-disk contents.

### `/lost+found` is filesystem-specific

On many ext-family filesystems, the root of a filesystem has a `lost+found` directory for file fragments recovered by filesystem checks. It is not a standard top-level Linux directory, and it may appear at the root of a separately mounted filesystem.

## Find the right place

| If you need to… | Start with… |
|---|---|
| Change system-wide settings | `/etc` and the relevant service’s documentation |
| Install a distro-managed program | Your package manager; files commonly land under `/usr` |
| Install software manually for all users | `/usr/local` (follow the software’s install guidance) |
| Save personal documents | A directory under `/home/<user>` |
| Inspect logs | `journalctl` and `/var/log` |
| Store durable application state | The service’s configured data directory, commonly under `/var/lib` |
| Attach a disk temporarily | `/mnt/<name>`; inspect with `findmnt` |
| Put a file on a mounted drive | Verify the mount first with `findmnt -T <path>` |
| Find what is filling a filesystem | `df -hT`, then `du` on that mount; remember deleted-but-open files can still consume space |

## Sources and further reading

This guide summarizes common conventions; distributions define some paths differently. For normative detail and modern systemd conventions, see:

- [Filesystem Hierarchy Standard (FHS)](https://specifications.freedesktop.org/fhs/latest/)
- [`hier(7)` — Linux manual page](https://man7.org/linux/man-pages/man7/hier.7.html)
- [`file-hierarchy(7)` — systemd’s modern filesystem layout](https://www.freedesktop.org/software/systemd/man/latest/file-hierarchy.html)

## Contributing

Corrections and distro-specific examples are welcome. Please keep explanations concise, distinguish standards from distribution choices, and include a reliable reference for factual changes. Open an issue for a proposed addition or submit a pull request with the change.

## License

This guide is offered under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Include a copy of the license in the repository when publishing so the terms travel with the guide.
