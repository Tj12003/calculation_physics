# 03 核心算法（受限版）

当前给出 FCIQMC 通用 3 条核心流程，**非本仓库源码确认版**。

## 算法A：Walker spawning/death
- 目标：用随机采样逼近虚时间演化。
- 输入：当前 walkers、连接矩阵元、时间步长。
- 输出：下一步 walkers 候选增减。
- 关键步骤：按耦合概率生成 spawn；按对角元与 shift 做 death/cloning。

伪代码：
```
for each occupied determinant D:
  sample connected D'
  spawn walkers to D' with prob ~ |H_DD'| * dt
  adjust walkers on D by (H_DD - S) * dt
```

## 算法B：Annihilation
- 目标：正负符号 walkers 抵消，缓解符号问题。
- 并行实现常见难点：同一 determinant 的 walkers 可能跨 rank 产生，需要通信后再合并。

## 算法C：Shift & energy estimator
- 目标：控制总种群并估计能量。
- 常见输出：projected energy、shift 序列、误差估计。

> 我不确定点：该仓库是否实现 initiator 近似、semi-stochastic、spawn cutoff、blocking analysis；需源码确认。
