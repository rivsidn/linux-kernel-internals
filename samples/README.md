# 内核实验示例

各示例保留自己的源码和构建入口。部分示例依赖特定的 Linux 版本或内核配置。

- [Hello World 内核模块](hello_world/)
- [内核线程](kthread/)和 [RCU](rcu/)
- [锁调试](lockdep/)和[跟踪](tracing/)

从仓库根目录构建 Hello World 示例。默认使用当前运行内核的构建目录。

```bash
make -C samples/hello_world
```

使用其他内核版本时，通过 `KDIR` 指向已准备好的内核构建目录。

```bash
make -C samples/hello_world KDIR=/path/to/kernel/build
```
