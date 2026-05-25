# 01 主流程识别（受限版）

当前无法访问源码，因此不能给出真实 `main()` 调用链。以下是 FCIQMC-MPI 项目常见主流程模板（待你提供源码后逐项替换为真实函数/文件）。

1. 入口：`main()`
2. 初始化 MPI：`MPI_Init`、`MPI_Comm_rank/size`
3. 读取输入：配置文件/命令行
4. 初始化物理对象：基底、哈密顿量访问器、随机数引擎
5. 初始化 walkers 分布
6. 主迭代循环：spawn / death / annihilation / shift 更新
7. 统计采样与收敛判断
8. MPI 归约、输出
9. `MPI_Finalize`

## 你优先应理解的“候选核心对象”（待源码确认）
- 输入配置类（Config）
- determinant 表示类
- 哈密顿量矩阵元查询函数
- walker 容器
- annihilation 过程
- shift/参考能量更新函数
- 统计模块（均值、方差、blocking）
- MPI 通信封装
