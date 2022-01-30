# Release Goals
* minimal bootstrap contains only the essentials required for tdnf to fetch and install packages
* packages provided via tdnf
* core subset of packages compiled with clang

# Minimal Bootstrap
## Requirements
* IRIX chroot
* list of packages that tdnf requires
* packages rebuilt
* packages installed into chroot
* tarball of /usr/sgug from chroot after package installation
* testing to ensure tdnf can fetch and install packages

## IRIX chroot
### chroot creation
```
# as root
cd /root
mkdir -p chroot
cd chroot

mkdir -p dev
mkdir -p usr
mkdir -p usr/sgug
rsync -av /bin .
rsync -av /dev .
rsync -av /etc .
rsync -av /lib .
rsync -av /lib32 .
rsync -av /sbin .
rsync -av /usr/bin usr/
rsync -av /usr/sbin usr/
rsync -av /usr/etc usr/.
rsync -av /usr/lib usr/.
rsync -av /usr/lib32 usr/.
rsync -av /usr/sgug/etc usr/sgug/etc/.
cd ..

tar cvzf irix_chroot.tar.gz chroot

# as non-root user
sudo tar xvzf irix_chroot.tar.gz 
# if you don't untar with sudo, it won't create the devices properly
```
### chroot usage
Test the chroot after extracting it
```
# note that '/bin/csh' is absolute only within the context of the chroot
sudo chroot ./chroot /bin/csh
# run 'ls' to confirm the chroot works
ls
# run sgugshell to confirm that works
/usr/sgug/bin/sgugshell
```

### Notes on creating devices
```
# you shouldn't have to do this, but note that IRIX devices have different ids than Linux ones
sudo mknod -m 666 ./chroot/dev/ptmx c 10 14
sudo mknod -m 644 ./chroot/dev/random c 39 0
sudo mknod -m 644 ./chroot/dev/urandom c 39 0
sudo mknod -m 666 ./chroot/dev/zero c 37 0
sudo mknod -m 666 ./chroot/dev/tty c 2 0
```



