# Tracking Upstream Projects

This is still being designed, RFEs are welcome.

In order to acheive the goal of being OS-independent, the system needs to track something that is common throughout all the operating systems. After a few discussions, it seems that the only common thing are the upstream sources. That's why faf should consider each upstream tarball a separate project. A package in a Linux distribution may be consisting of several upstream projects, some application may even ship embedded versions of libraries (e.g. gtk or Qt).

Examples:
* `ABRT` = `https://fedorahosted.org/released/abrt/abrt-$VERSION.tar.gz`
* `GNOME Control Center` = `http://ftp.gnome.org/pub/GNOME/core/$MAJOR/$MINOR/sources/gnome-control-center-$VERSION.tar.xz`
* `XFCE4 Session` = `http://archive.xfce.org/xfce/$VERSION/src/xfce4-session-$VERSION.tar.bz2`
* `Linux kernel` = `https://www.kernel.org/pub/linux/kernel/$MAJOR/linux-$VERSION.tar.bz2`
* `GNU libc` = `http://ftp.gnu.org/gnu/glibc/glibc-$VERSION.tar.xz`

**Note:** An initial list of projects may easily be parsed from RPM's specfiles of a single distribution. What about others DEB, TGZ, ...?