# D/os
_δέος (déos)_ — Dee Operating System

[![Discord Chat](https://img.shields.io/discord/829063383008411738?logo=discord&style=for-the-badge)](https://discord.gg/6XpbT785kn)

## Design choices

| Component | Implementation |
|-----------|----------------|
| Kernel    | [Linux][1] |
| init      | [Android init][2] |
| device manager | [Android ueventd][14] + [libudev-zero][15] |
| libc      | [musl][3] |
| libc++    | [LLVM libc++][4] |
| Compiler  | [LLVM clang][6] |
| Linker    | [mold][11] |
| TLS       | [BoringSSL][16] |
| Unwinding | [LLVM libunwind][13] |
| system shell | [MirBSD Korn Shell (mksh)][17] |
| user shell | [fish][18] |
| Display   | [Wayland][5] (compositor TBD) |
| terminal  | [kitty][19]
| GUI       | [Android Binder][7] + [OpenBinder][8] + [libbe][9] + [Verdigris][10] |

[1]: https://www.kernel.org
[2]: https://android.googlesource.com/platform/system/core/+/master/init/README.md
[3]: https://musl.libc.org
[4]: https://libcxx.llvm.org
[5]: https://wayland.freedesktop.org
[6]: https://clang.llvm.org
[7]: https://elinux.org/Android_Binder
[8]: http://www.angryredplanet.com/~hackbod/openbinder/docs/html/
[9]: https://www.haiku-os.org/legacy-docs/bebook/index.html
[10]: https://woboq.com/blog/verdigris-qt-without-moc.html
[11]: https://github.com/rui314/mold
[13]: https://bcain-llvm.readthedocs.io/projects/libunwind/en/latest/
[14]: https://android.googlesource.com/platform/system/core/+/master/init/README.ueventd.md
[15]: https://github.com/illiliti/libudev-zero
[16]: https://boringssl.googlesource.com/boringssl/
[17]: http://www.mirbsd.org/mksh.htm
[18]: https://fishshell.com
[19]: https://sw.kovidgoyal.net/kitty/

## Supported Architectures

* AMD64 / x86_64
