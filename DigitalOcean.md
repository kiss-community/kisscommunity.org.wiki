# here is a quick build/install log to getting kiss up and running on digital ocean

# 1. Create a digitalocean droplet

I recommend using way more than the default cpu for install, then migrate to a smaller instance afterwards

    dropletid=$(
      doctl compute droplet create \
        --image debian-10-x64 \
        --size s-1vcpu-1gb \
        --region nyc1 \
        --enable-ipv6 \
        --enable-backups \
        --format ID \
        --no-header \
        kiss
    )

## Turn the droplet off and launch the recovery console

    doctl compute droplet-action power-off $dropletid
    open https://cloud.digitalocean.com/droplets/$dropletid/recovery
    # click 'Boot from Recovery ISO'
    open https://cloud.digitalocean.com/droplets/$dropletid/access
    # click 'Launch Recovery Console'

## Reformat and remount filesystem

    mkfs.ext4 /dev/disk/by-partlabel/Linux\\x20filesystem
    mount /dev/disk/by-partlabel/Linux\\x20filesystem /mnt

# 2. Install KISS

## Choose a kiss version

    version=2021.7-9
    url=https://github.com/kisslinux/repo/releases/download/$version
    file=kiss-chroot-$version.tar.xz

## Download and verify the root filesystem

    cd /mnt
    curl -fLO "$url/$file"
    # verify the integrity of the download
    curl -fLO "$url/$file.sha256"
    sha256sum -c < "$file.sha256"
    # verify the file came from dylan
    curl -fLO "$url/$file.asc"
    gpg --keyserver keyserver.ubuntu.com --recv-key 13295DAC2CF13B5C
    gpg --verify "$file.asc"

## Extract and enter the kiss system

    tar xf "$file"
    # had to specify shell here
    SHELL=/bin/sh /mnt/bin/chroot /mnt

## Enable the main repository

    KISS_PATH=/var/db/kiss/repos/repo/core:/var/db/kiss/repos/repo/extra
    echo "export KISS_PATH=$KISS_PATH" > /etc/profile.d/repo.sh
    mkdir /var/db/kiss/repos
    cd /var/db/kiss/repos
    git clone https://github.com/kisslinux/repo
    source /etc/profile

## Enable signature verification

    kiss build gnupg1
    gpg --keyserver keyserver.ubuntu.com --recv-key 13295DAC2CF13B5C
    echo trusted-key 0x13295DAC2CF13B5C >> /root/.gnupg/gpg.conf
    git -C /var/db/kiss/repos/repo config merge.verifySignatures true

## Update and rebuild the system

    echo 'export CFLAGS="-march=native"' >> /etc/profile.d/compileflags.sh
    echo 'export CXXFLAGS="$CFLAGS"' >> /etc/profile.d/compileflags.sh
    cores=$(grep cores /proc/cpuinfo | head -n1 | awk '{print $4}')
    echo "export MAKEFLAGS=\"-j$cores\"" >> /etc/profile.d/compileflags.sh
    source /etc/profile
    kiss update # will update the package manager first
    kiss update
    # optional, rebuild the entire system:
    cd /var/db/kiss/installed && kiss build *

## Download a kernel so you can boot

    version=5.13.13
    url=https://cdn.kernel.org/pub/linux/kernel/v5.x/linux-$version.tar.xz
    file=linux-$version.tar.xz
    cd
    curl -fLO $url
    tar xf $file

## Build and install the kernel

    kiss build libelf perl
    cd linux-$version
    make defconfig
    cp .config $HOME/config
    sed '/<stdlib.h>/a #include <linux/stddef.h>' tools/objtool/arch/x86/decode.c > _
    mv -f _ tools/objtool/arch/x86/decode.c
    make -j$cores
    make install
    make modules_install
    mv /boot/vmlinuz /boot/vmlinux-$version
    mv /boot/System.map /boot/System.map-$version

# 3. Power off, backup, and boot

    dropletid=$(doctl compute droplet get kiss --format ID --no-header)
    doctl compute droplet power-off $dropletid
    doctl compute droplet-action snapshot $dropletid
    doctl compute droplet power-on $dropletid