# Setup
* ps2sdk (posix)
* gcc-3.2.3.tar.bz2
* binutils-2.14.tar.bz2
* the patches from ps2toolchain in my_changes branch
## Setup environment
```sh
mkdir cross-ps2
export PKGTMP="$PWD/cross-ps2"
export BLDTMP="$PWD"
cd ps2sdk
git checkout posix
cd ..
```
## Patching binutils
### Main patch
```sh
tar xjf binutils-2.14.tar.bz2
cd binutils-2.14
patch -p1 -i ../binutils-2.14-PS2.patch
```
### Disable makeinfo
```sh
patch -p0 -i ../binutils-2.14-disable-makeinfo-when-texinfo-is-too-new.patch
```
### Add DESTDIR support
```sh
patch -p1 -i ../binutils-2.14-destdir.patch
cd ..
```
## Patching gcc
### Main patch
```sh
tar xjf gcc-core-3.2.3.tar.bz2
tar xjf gcc-g++-3.2.3.tar.bz2
cd gcc-3.2.3
patch -p1 -i ../gcc-3.2.3-PS2.patch
```
### Fix ICE regarding C++ templates
```sh
patch -p1 -i ../gcc32-c++-classfn-member-template.patch
```
### Fix conflict building libgcc with multiple jobs
```sh
patch -p0 -i ../gcc32-mklibgcc-serialize-crtfiles-PS2.patch
```
### Fix poisoned malloc error with newer bison and flex
```sh
patch -p0 -i ../../gcc-3.2.3-poisoned-malloc.patch
```
### Fix various build warnings and possible bugs
```sh
patch -p1 -i ../gcc-3.2.3-fix-warnings.patch
```
### Fix `Copying no to...` bug, infinite sys-include mkdir loop, and fix fixinc
```sh
patch -p1 -i ../gcc-3.2.3-remove-sysinclude.diff
```
### Prevent file conflicts
```sh
sed -i 's/install_to_$(INSTALL_DEST) //' libiberty/Makefile.in
patch -p1 -i ../gcc-3.2.3-c++filt-gnu.patch
```
### Finally, patch in support for ps2sdk's libc
```sh
patch -p1 -i ../gcc-3.2.3-ps2sdk.diff
cd ..
```
## Compiling binutils
### Notes
* I used gcc-3.4.6 to compile
* Alternative flags for Darwin: CC=/usr/bin/gcc CXX=/usr/bin/g++ LD=/usr/bin/ld CFLAGS="-O0 -ansi -Wno-implicit-int -Wno-return-type"
* The 'find' commands are for stripping symbols which doesn't need to be done.
### EE
```sh
mkdir ee-binutils
cd ee-binutils
CFLAGS="$CFLAGS -O0 -D_FORTIFY_SOURCE=0" CC=gcc-3.4 ../binutils-2.14/configure --prefix="/opt/ps2dev/ee" --target="ee" --host=x86_64-linux-gnu
CFLAGS="$CFLAGS -O0 -D_FORTIFY_SOURCE=0" CC=gcc-3.4 make clean
CFLAGS="$CFLAGS -O0 -D_FORTIFY_SOURCE=0" CC=gcc-3.4 make
CFLAGS="$CFLAGS -O0 -D_FORTIFY_SOURCE=0" CC=gcc-3.4 make DESTDIR=$PKGTMP install
cd $PKGTMP/opt/ps2dev/ee/bin
find . | xargs file | grep "executable" | grep ELF | cut -f 1 -d : | xargs strip --strip-unneeded 2> /dev/null
cd $PKGTMP/opt/ps2dev/ee/ee/bin
find . | xargs file | grep "executable" | grep ELF | cut -f 1 -d : | xargs strip --strip-unneeded 2> /dev/null
cd $BLDTMP
```
### IOP
```sh
mkdir iop-binutils
cd iop-binutils
CFLAGS="$CFLAGS -O0 -D_FORTIFY_SOURCE=0" CC=gcc-3.4 ../binutils-2.14/configure --prefix="/opt/ps2dev/iop" --target="iop" --host=x86_64-linux-gnu
CFLAGS="$CFLAGS -O0 -D_FORTIFY_SOURCE=0" CC=gcc-3.4 make clean
CFLAGS="$CFLAGS -O0 -D_FORTIFY_SOURCE=0" CC=gcc-3.4 make
CFLAGS="$CFLAGS -O0 -D_FORTIFY_SOURCE=0" CC=gcc-3.4 make DESTDIR=$PKGTMP install
cd $PKGTMP/opt/ps2dev/iop/bin
find . | xargs file | grep "executable" | grep ELF | cut -f 1 -d : | xargs strip --strip-unneeded 2> /dev/null
cd $PKGTMP/opt/ps2dev/iop/iop/bin
find . | xargs file | grep "executable" | grep ELF | cut -f 1 -d : | xargs strip --strip-unneeded 2> /dev/null
cd $BLDTMP
```
### DVP
```sh
mkdir dvp-binutils
cd dvp-binutils
CFLAGS="$CFLAGS -O0 -D_FORTIFY_SOURCE=0" CC=gcc-3.4 ../binutils-2.14/configure --prefix="/opt/ps2dev/dvp" --target="dvp" --host=x86_64-linux-gnu
CFLAGS="$CFLAGS -O0 -D_FORTIFY_SOURCE=0" CC=gcc-3.4 make clean
CFLAGS="$CFLAGS -O0 -D_FORTIFY_SOURCE=0" CC=gcc-3.4 make
CFLAGS="$CFLAGS -O0 -D_FORTIFY_SOURCE=0" CC=gcc-3.4 make DESTDIR=$PKGTMP install
cd $PKGTMP/opt/ps2dev/dvp/bin
find . | xargs file | grep "executable" | grep ELF | cut -f 1 -d : | xargs strip --strip-unneeded 2> /dev/null
cd $PKGTMP/opt/ps2dev/dvp/dvp/bin
find . | xargs file | grep "executable" | grep ELF | cut -f 1 -d : | xargs strip --strip-unneeded 2> /dev/null
cd $BLDTMP
```
## ps2sdk headers
```sh
export PS2SDK=$PKGTMP/opt/ps2dev/ps2sdk
cd ps2sdk
make install-headers
mkdir -p $PKGTMP/opt/ps2dev/ee/ee
cd $PKGTMP/opt/ps2dev/ee/ee
ln -s ../../ps2sdk/ee/include include
cd $BLDTMP
```
## Install binutils and headers
The cross-ps2 folder now contains the files needed to compile gcc-3.2.3. Copy, not move, the ps2dev folder inside to /opt.

## Compiling gcc
### EE
```sh
export PATH=$PATH:/opt/ps2dev/ee/bin
mkdir ee-build
cd ee-build
CC=gcc-3.4 ../gcc-3.2.3/configure --prefix="/opt/ps2dev/ee" --target="ee" --enable-languages="c,c++" --with-ps2sdk --with-headers --enable-cxx-flags="-G0" --host=x86_64-linux-gnu
CC=gcc-3.4 make clean
CC=gcc-3.4 CFLAGS_FOR_TARGET="-G0" make
CC=gcc-3.4 make -j1 DESTDIR=$PKGTMP install
cd $PKGTMP/opt/ps2dev/ee/bin
find . | xargs file | grep "executable" | grep ELF | cut -f 1 -d : | xargs strip --strip-unneeded 2> /dev/null
cd $PKGTMP/opt/ps2dev/ee/lib/gcc-lib/ee/3.2.3
for _file in "cc1" "cc1plus" "collect2" "cpp0" "tradcpp0"; do \
strip --strip-unneeded $_file; done
cd $BLDTMP
```
### IOP
```sh
export PATH=$PATH:/opt/ps2dev/iop/bin
mkdir iop-build
cd iop-build
CC=gcc-3.4 ../gcc-3.2.3/configure --prefix="/opt/ps2dev/iop" --target="iop" --enable-languages="c" --with-newlib --without-headers --host=x86_64-linux-gnu
CC=gcc-3.4 make clean
CC=gcc-3.4 CFLAGS_FOR_TARGET="-G0" make
CC=gcc-3.4 make -j1 DESTDIR=$PKGTMP install
cd $PKGTMP/opt/ps2dev/iop/bin
find . | xargs file | grep "executable" | grep ELF | cut -f 1 -d : | xargs strip --strip-unneeded 2> /dev/null
cd $PKGTMP/opt/ps2dev/iop/lib/gcc-lib/iop/3.2.3
for _file in "cc1" "collect2" "cpp0" "tradcpp0"; do \
strip --strip-unneeded $_file; done
cd $BLDTMP
```
In the cross-ps2 folder should be a complete build environment.
Copy the ps2dev folder to /opt
## Build ps2sdk
```sh
export PS2DEV=/opt/ps2dev
export PS2SDK=/opt/ps2dev/ps2sdk
export PATH="$PATH:$PS2DEV/ee/bin:$PS2DEV/iop/bin:$PS2DEV/dvp/bin:$PS2SDK/bin"
cd ps2sdk
make -r -j 4
```