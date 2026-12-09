
# notes.md

## Toolchain used
```
aarch64-linux-gcc --version
```

- aarch64-linux-gcc.br_real (Buildroot 2021.11-12449-g1bef613319) 13.3.0

## Build command
```
export PATH=/home/gabriel/Laser/curso-yocto/toolchain/aarch64--glibc--stable-2024.05-1/bin:$PATH
export CROSS_COMPILE=aarch64-linux-
make clean
make

#Verification
file hello
file libmessage.so
aarch64-linux-readelf -d hello
aarch64-linux-readelf -d libmessage.so
aarch64-linux-readelf -s hello
aarch64-linux-readelf -s libmessage.so
```

## Runtime-loader choice

Runtime shared library search path is configured using RPATH and $ORIGIN in Makefile (-Wl,-rpath,'$$ORIGIN')
I chose `RPATH` with `$ORIGIN` instead of `LD_LIBRARY_PATH` so that the executable is self-contained and portable. At runtime, the dynamic loader replaces `$ORIGIN` with the directory where `hello` is located, allowing it to find `libmessage.so` automatically in the same folder without relying on host-specific paths or setting environment variables before execution.