---
title: 本章小结
---

- 一个映射$T$保持$\mu$如果$\mu(T^{-1}A) = \mu(A)$对每个可测$A$成立。只需检验一个π系统或函数的积分即可。
- 环面映射保持$m$当且仅当$\det A \ne 0$；此时它可逆当且仅当$\lvert \det A \rvert = 1$。证明使用了傅里叶系数。
- 平移在第一个分布为平稳分布时，能保持马尔可夫链的规律。二进制数字将硬币平移变换变为倍增映射。
- 测度$\rho \, dm$不变，当且仅当$\mathcal{L}\rho = \rho$。
- 斜积保持乘积测度。每个标准系统都是某个可逆系统的因子；这个可逆系统就是它的自然扩张。
- $U_T$总是等距变换。若$T$可逆，则它是酉算子；在标准空间上，也只有这时它才是酉算子。
- 若不变集的测度只能是$0$或$1$，则称系统是遍历的。等价的说法是：方程$f \circ T = f$的解都是常数。
- 无理旋转、倍增映射和伯努利移位都是遍历的。
- 精确轨道需要对一个大的奇数取模的整数。乌拉姆的方法从一个随机矩阵中求出密度。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $T_*\mu$ | $\mu$在$T$下的像 | @sec:mps-systems |
| $R_\alpha$ | 绕或平移 $\alpha$ | @sec:mps-torus |
| $e_k$ | 波 $e^{2 \pi i \, k \cdot x}$ | @sec:mps-torus |
| $\Sigma_k$, $\Sigma_k^{\pm}$ | 一维与二维的$k$符号序列 | @sec:mps-shifts |
| $[w]$ | 圆柱的单词 $w$ | @sec:mps-shifts |
| $\mathcal{L}$ | 转移算子 | @sec:mps-density |
| $\widehat{T}$ | $T$的自然扩展 | @sec:mps-constructions |
| $U_T$ | Koopman 操作子，$f \mapsto f \circ T$ | @sec:mps-koopman |
