---
title: 本章小结
---

- $b(n)$的增长类型是准等距不变量（@prop:grow-invariant）。$b(n)^{1/n}$的极限存在，且它大于$1$这一性质与生成元无关（@prop:grow-rate）。
- 有限生成的nilpotent群具有多项式增长（@thm:grow-nilpotent）。对于$H(\mathbb{Z})$，其增长类型为$n^4$（@prop:grow-heisenberg）。
- 若$G$具有亚指数增长且映射到$\mathbb{Z}$，则其核是有限生成的（@lem:grow-milnor）。一个有限生成的可解群要么具有指数增长，要么是虚nilpotent的（@thm:grow-milnor-wolf）。
- 一个无限群的亚指数增长具有非恒定的调和利普希茨函数（@thm:grow-harmonic-exists）。若增长是多项式型，则所有带常数的调和利普希茨函数构成有限维空间（@thm:grow-kleiner）。
- 一个由酉矩阵构成的、具有多项式增长的有限生成群是虚阿贝尔群（@thm:grow-unitary）。
- 一个有限生成群具有多项式增长当且仅当它是虚nilpotent群（@thm:grow-gromov）。因此，与nilpotent群准等距的群是虚nilpotent群（@cor:grow-rigidity）。
- 格里戈里奇克群是无限的，每个元素都有有限阶（@thm:grow-grigorchuk），其增长是介于多项式与指数之间的（@thm:grow-intermediate）。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $b(n)$ | 群中球 $B(n)$ 的元素个数 | @sec:grow-functions |
| $f \lesssim g$ | $f(n) \leq C g(Cn)$ 对于某些 $C$ 和所有 $n \geq 1$ | @sec:grow-functions |
| $\omega$ | $b(n)^{1/n}$的极限 | @sec:grow-functions |
| $\operatorname{Lip}(f)$ | $f$ 的最小 Lipschitz 常数 | @sec:grow-harmonic |
| $\lvert \nabla f \rvert^2(x)$ | $(f(xs) - f(x))^2$在$s \in S$上的和 | @sec:grow-harmonic |
| $\rho(g)$ | 右侧翻译 $(\rho(g)f)(x) = f(xg)$ | @sec:grow-harmonic |
| $\Delta$ | 运算符 $1 - A$，其中 $A$ 是 $\rho(s)$ 的平均值 | @sec:grow-harmonic |
| $Q_R$ | 形式 $Q_R(f) = \sum_{B(R)} f^2$ | @sec:grow-kleiner |
| $\mathfrak{G}$ | 兰兰的群 | @sec:grow-intermediate |
| $(g_0, g_1)$ | 元素的两个部分保持$0$和$1$ | @sec:grow-intermediate |
