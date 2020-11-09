# Installing cross-compiler for Windows

First install WSL:

1. Open **Windows Store**. Seach for **Ubuntu LTS** and install it.
1. Press **Window** button, find **Turn Windows feature on or off** and enable **Windows Subsystem for Linux**. Restart the computer.

Then open Ubuntu terminal and:

```sh
sudo apt update
sudo apt install -y \
                 build-essential \
                 bison \
                 flex \
                 libgmp3-dev \
                 libmpc-dev \
                 libmpfr-dev \
                 textinfo

export PREFIX="/usr/local/x86_64elfgcc"
export PATH="$PREFIX/bin:$PATH"
export TARGET=x86_64-elf

mkdir /tmp/src
cd /tmp/src
curl -O http://ftp.gnu.org/gnu/binutils/binutils-2.35.1.tar.gz
curl -O http://ftp.gnu.org/gnu/gcc/gcc-10.2.0/gcc-10.2.0.tar.gz
tar xf binutils-2.35.1.tar.gz
tar xf gcc-10.2.0.tar.gz

mkdir binutils-build
cd binutils-build
../binutils-2.35.1/configure --target=$TARGET --prefix=$PREFIX --enable-interwork --enable-multilib --disable-nls --disable-werr 2>&1 | \
   tee binutils-build.log
sudo make all install

cd /tmp/src
mkdir gcc-build
cd gcc-build
../gcc-10.2.0/configure --target=$TARGET --prefix=$PREFIX --disable-nls --disable-libssp --enable-language=c++ --without-headers 2>&1 | \
   tee gcc-build.log
sudo make all-gcc
sudo make all-target-libgcc
sudo make install-gcc
sudo make install-target-libgcc

# Binaries are installed in:
# ls /usr/local/x86_64elfgcc/bin
```
