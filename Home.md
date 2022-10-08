# open-vm-tools for NetBSD

## Get the source

```
$ git clone -b netbsd https://github.com/jaredmcneill/open-vm-tools
```

## Build

```
$ cd open-vm-tools/open-vm-tools
$ autoreconf -vif
$ ./configure
$ gmake
$ sudo gmake install
```

## Installation

After building and installing VMware Tools on NetBSD, add the following to /etc/rc.local:

```
/sbin/drvctl -d vmt0 >/dev/null 2>&1

echo -n 'Starting VMware Tools:'

echo -n ' vmtoolsd'
/usr/local/bin/vmtoolsd -b /var/run/vmtoolsd.pid

echo -n ' vmblock-fuse'
test -h /var/run/vmblock || \
    ln -sf /var/run/vmblock-fuse/blockdir /var/run/vmblock
mkdir -p /var/run/vmblock-fuse
/usr/local/bin/vmware-vmblock-fuse /var/run/vmblock-fuse

echo -n ' vmhgfs-fuse'
mkdir -p /mnt/hgfs
/usr/local/bin/vmhgfs-fuse .host:/ /mnt/hgfs

echo '.'
```

You need to start `/usr/local/bin/vmware-user` under X before starting your window manager. You can either do this in your Xinit/Xsession file or, if your window manager supports XDG autostart files, use `/usr/local/etc/xdg/autostart/vmware-user.desktop`.
