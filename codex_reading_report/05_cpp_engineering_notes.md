# 05 C++ 工程补课笔记（受限版）

> 由于未取到源码，本节先给“看到这些特征时该怎么理解”的阅读指南。

- `class/struct`：看它是不是“状态 + 操作”打包（如 WalkerPool、Hamiltonian）。
- 构造/析构：常用于申请/释放 MPI 资源、文件句柄。
- `public/private`：public 是对外接口，private 是内部细节。
- 头源分离：`.h/.hpp` 放声明，`.cpp` 放实现；先看声明抓接口，再看实现。
- `const &`：避免复制且承诺不改数据。
- 模板：常见于容器工具、哈希、数值内核泛型化。
- 命名空间：降低大型工程命名冲突。
- 宏：可能用于开关 MPI/OpenMP、调试日志级别。
- STL 在工程里：`vector/unordered_map` 常用于 determinant→walker 映射。
- 构建系统：CMake/Makefile 决定怎么链接 MPI 与数学库。
