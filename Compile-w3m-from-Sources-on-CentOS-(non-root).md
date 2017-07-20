```
./mktable: error while loading shared libraries: libgc.so.1: cannot open shared object file: No such file or directory
```

没有 `root` 权限，去编译了 `libgc`。

大致按照 http://www.linuxfromscratch.org/blfs/view/cvs/basicnet/w3m.html 来操作。

根据依赖依次安装了 `libatomic_ops`, `libgc 7.6.0`

`./configure` 的时候也加了 `LDFLAGS=-L$HOME/.local/lib/libgc.so.1`。

搜到个[类似事件](http://lixiang7.lofter.com/post/1b42fc_92d33f)，冷静下来看一会报错信息，如今才意识到，`./configure` 需要 `libgc.so.1`，`mktable` 等其他文件还是看环境变量的，可能并不知道 `LDFLAGS` 里添的路径(我还怀疑是不是这个 `configure` 文件没写好)。 加了 export LD_LIBRARY_PATH=$HOME/.local/lib/libgc.so.1 编译通过。后面使用的时候如果不加这个 `export`，还会报 `w3m: error while loading shared libraries: libgc.so.1: cannot open shared object file: No such file or directory`。

没有 `root` 权限的我默默把 `export LD_LIBRARY_PATH` 加入 `env.sh` 里，然后在 `.zshrc` 或 `.bashrc` 里 `source` 一下。

最后回顾一眼可怕的报错 😨 ：

```
gcc  -I. -I. -I/home/voiceuser/.local/include -I./libwc -I/home/voiceuser/.local/include    -DHAVE_CONFIG_H -DAUXBIN_DIR=\"/home/voiceuser/.local/libexec/w3m\" -DCGIBIN_DIR=\"/home/voiceuser/.local/libexec/w3m/cgi-bin\" -DHELP_DIR=\"/home/voiceuser/.local/share/w3m\" -DETC_DIR=\"/home/voiceuser/.local/etc\" -DCONF_DIR=\"/home/voiceuser/.local/etc/w3m\" -DRC_DIR=\"~/.w3m\" -DLOCALEDIR=\"/home/voiceuser/.local/share/locale\" -o mktable mktable.o dummy.o Str.o hash.o myctype.o -L/home/voiceuser/.local/lib -lm  -lbsd -lnsl -ldl -lgc
sort funcname.tab | gawk -f ./functable.awk > functable.tab
./mktable 100 functable.tab > functable.c
./mktable: error while loading shared libraries: libgc.so.1: cannot open shared object file: No such file or directory
make: *** [functable.c] Error 127
```