# Building gcc-3.4.6 

I started using gcc-3.4.6 to cross-compile binutils-2.14 and gcc-3.2.2 some years back to avoid having to downgrade to older versions of Linux.

This is just a rough list of the problems and solutions I went through to get a successful build of gcc-3.4.6 on the latest 64-bit version of Debian/Ubuntu based OSes. It runs, but I'm not sure if it's sane. I didn't try to cross-compile gcc-3.2.3, yet.

#Configure gcc
##Prevent fixincludes from running 
```bash
sed -i -e 's@\./fixinc\.sh@-c true@' gcc/Makefile.in
```
##Prevent old libiberty from installing
```bash
sed -i 's/install_to_$(INSTALL_DEST) //' libiberty/Makefile.in
```
##Fix internal paths for new Multiarch spec
The [Multiarch](https://wiki.debian.org/Multiarch) spec has changed at least twice since gcc-3.4.6's release so the 64-bit shared libraries aren't where they used to be. 

Right now "/lib32/ld-linux.so.2" is still softlinked to "/lib/ld-linux.so.2". The 64-bit version is in "/lib/x86_64-linux-gnu" on my machine, elementaryOS.

Change LINK_SPEC definition in gcc/config/i386/linux64.h to support new spec (around line 60).
```c
#define LINK_SPEC "%{!m32:-m elf_x86_64} %{m32:-m elf_i386} \
  %{shared:-shared} \
  %{!shared: \
    %{!static: \
      %{rdynamic:-export-dynamic} \
      %{m32:%{!dynamic-linker:-dynamic-linker /lib/ld-linux.so.2}} \
      %{!m32:%{!dynamic-linker:-dynamic-linker /lib/x86_64-linux-gnu/ld-linux-x86-64.so.2}}} \
    %{static:-static}}"
```
Change MULTILIB_OSDIRNAMES in gcc/config/i386/t-linux64 to support new spec.
```c
MULTILIB_OSDIRNAMES = ../lib/x86_64-linux-gnu ../lib32
```
**Warning**: The paths used might be different for your flavor of Linux and might change in the future.
##Configure options
```bash
../gcc-3.4.6/configure --prefix=/usr --disable-multilib --disable-nls \
  --enable-shared --enable-languages=c,c++ --enable-threads=posix \
  --mandir=/usr/share/man --libexec-dir=/usr/lib --libdir=/usr/lib \
  --enable-__cxa_atexit --enable-clocale=gnu --program-suffix=-3.4
```
**Note**: Remember to customize the prefix path. I use "/usr" because I roll my own deb packages so I can install using dpkg.
#Building and installing gcc
##Build
```bash
make --bootstrap
```
## Install
I use DESTDIR to install to a temporary directory to check out what files go where. I usually make sure the directory exists first by creating it.
```bash
mkdir $HOME/gcc-3.4.6-unique
make DESTDIR=$HOME/gcc-3.4.6-unique install
```
# Extra Steps
Extra steps to complete if installing into the system via dpkg or other package manager to "/usr".
##Remove old versions of standard shared/static libraries so they don't overwrite new ones
```bash
cd $HOME/gcc-3.4.6-unique/usr/lib
rm -r ./x86_64-linux-gnu
```
##Remove old versions of manpages that create install conflicts
```bash
cd $HOME/gcc-3.4.6-unique/usr/share/man
rm -r man7
```
##Compress the remaining manpages
```bash
cd $HOME/gcc-3.4.6-unique/usr/share/man/man1
gzip ./*
```
##Remove info files
The "/usr/info directory" moved to "/usr/share/info" but moving them might create a conflict.
```bash
cd $HOME/gcc-3.4.6-unique/usr
rm -r ./info
```
#Problems Encountered
##Error: 
* File stubs.h, stubs-32.h, or cdefs.h not found
* crti.o not compatible for architecture
* crti.o not found
* genmodes: No such file or directory

##Solution:
These are all related to multilib support. The internal programs that gcc builds, like genmodes, can't find "ld-linux-x86-64.so.2" because the path is changed. The programs build without error, just won't run. The crti.o errors stem from the same problem, I think. The search paths are missing or wrong. Compiling with a 64-bit compiler and linking 32-bit crti.o's or vice-versa. 

* Install gcc-multilib instead of using native compiler via apt-get. There's probably a better way but this works for now.
```bash
sudo apt-get install gcc-multilib g++-multilib libmpc-dev bison flex
```

* See [Fix internal paths for new Multiarch spec](#fix-internal-paths-for-new-multiarch-spec).

##Error:
* CXXABI_1.3.8 not found

##Solution:
I bypassed it by adding "--disable-nls" to the configuration options. It speeds up compile time, but it disables native language support so gcc only uses English. At some point while building the language support for libstdc++, gcc-3.4.6 decides to link system libraries to it's internally built libstdc++.so.6 which doesn't support the CXXABI_1.3.8 that's needed by newer libraries.
