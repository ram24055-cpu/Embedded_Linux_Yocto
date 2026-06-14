# Embedded_Linux_Yocto
To learn Embedded Linux and Yocto concepts.
Basic steps tp start Yocto-
$pwd
1.Always clone poky in home folder, It should be in home folder.
2. To create build for qemu arm64
Step1-
1.Setup build folder not through mkdir, through cmd source oe-nit script.
$souce oe-init-build-env ~/test_build
generally build folder should be outside poky, its good practice.
Never never enter into build folder throgh cd cmd, always enter through oe-init cmd.
$pwd
$ls
$cd /conf
$ls
some conf,.bb files folders created, thats why do not create folder throgh mkdir.
$tree
these called build configuration files
these 2 build conf files, without these files we can not proceed,
which machine, where it should buld folder -> this info in local.conf
$vim local.conf
1.    Machine Selection
Defoult is x86
uncomment qemuarm64
If no selection means ??= low precedence
If selected machine then ?= high presedense
now my machine is qemuarm64
2.    Where should download
By default is #DL_DIR ?= "${TOPDIR}/downloads"
in build directory, it will create floder download,
or create flolder where should download..
Create download folder in home, and share multiple build , so it will save memory.
4.    Share state, current states
Track the status of build
#SSTATE_DIR ?= "${TOPDIR}/sstate-cache"
no change here
5.    Distro -> no change
6.    Package management -> no change


Recepy in layers
bblayer.conf
you must write new added recipy

Five different types of images
1.core-image-minimal -> rootfs+some tools
2.core-image-full-cmdline ->rootfs+all tools
3.core-image-sato -> full image
4.core-image-westom ->full graphical application
5.core-image-toolchain ->only toolchain

$bitbake core-image-minimal
parsing recepies
build configuration
downloading, compiling software components
it will take 45 min

If delete folder
$rm -rf test_build/
You should not enter in build folder like cd arm64_build
Enter like this
$source poky/oe-init-build-env ./arm64_build/

$cd tmp
$cd deply
$ls
here images

how do I test image?
arm64_build$ runqemu qemuarm64 nographic
Login: root
pas : null

uname -r
cat /proc/cpuinfo
poweroff

================================
$cd tmp
$cd work
work is folder here build operation takes place, individual packages
$cd cortexa57-poky-linux
whatever manifest file have build packages, all are here
deply is folder , which contains output images
Log folder contains all logs

Yocto documentation -> Quick build








Author Ramdas Karhale
9405494144
