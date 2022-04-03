# D/os
_δέος (déos)_ — Dee Operating System

[![Discord Chat](https://img.shields.io/discord/829063383008411738?logo=discord&style=for-the-badge)](https://discord.gg/6XpbT785kn)

## Design choices

| Component | Implementation |
|-----------|----------------|
| Kernel    | [Linux][1] |
| init      | [Android Init][2] |
| libc      | [musl][3] |
| libc++    | [LLVM libc++][4] |
| Display   | [Wayland][5] + [Wayfire][6] |
| GUI       | [Android Binder][7] + [OpenBinder][8] + [libbe][9] + [Verdigris][10] |

[1]: https://www.kernel.org
[2]: https://android.googlesource.com/platform/system/core/+/master/init/README.md
[3]: https://musl.libc.org
[4]: https://libcxx.llvm.org
[5]: https://wayland.freedesktop.org
[6]: https://wayfire.org
[7]: https://elinux.org/Android_Binder
[8]: http://www.angryredplanet.com/~hackbod/openbinder/docs/html/
[9]: https://www.haiku-os.org/legacy-docs/bebook/index.html
[10]: https://woboq.com/blog/verdigris-qt-without-moc.html