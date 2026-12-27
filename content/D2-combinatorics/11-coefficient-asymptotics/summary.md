---
title: 本章小结
---

- 当$a_n/b_n \to 1$时，记作$a_n \sim b_n$。大多数计数结果都可以写成$a_n \sim C K^n n^\beta$的形式。指数增长率$K$是$\lvert a_n \rvert^{1/n}$的最大聚点。如果相邻两项的比值$a_{n+1}/a_n$趋于$K$，那么方根序列也趋于同一个值。看比值怎样接近$K(1 + \beta/n)$，还能推测$\beta$的值。
- $\sum a_n z^n$的收敛半径是$1/K$，它是从0到$A(z)$在复平面上最近奇点的距离。对于非负系数，点$z = R$是一个奇点（Vivanti和Pringsheim）。
- 对于有理函数，若其最大重数为$m$的主导根$\rho$位于圆周上，则$a_n \sim \frac{P(\rho)}{Q_1(\rho)(m - 1)!} n^{m-1}\rho^{-n}$。多个主导根会产生振荡。
- 若一个函数在离 0 最近的$\rho$处有一个简单极点，则$a_n = c\rho^{-n} + O(r^{-n})$，其中$r$小于到下一个奇点的距离。有序集合划分满足$a_n \sim n!/\bigl(2(\log 2)^{n+1}\bigr)$，而$D_n$是最接近$n!/e$的整数。
- 鞍点界：对非负系数和任意$r$，有$a_n \le A(r)/r^n$。最优的$r$满足$rA'(r)/A(r) = n$。由此得到$n! \ge (n/e)^n$，以及对贝尔数的界，还有$p(n) \le e^{\pi\sqrt{2n/3}}$。
- 鞍点法：$a_n$是圆上的积分，在鞍点处被积函数接近高斯函数，因此$a_n \sim A(r_n)/\bigl(r_n^n\sqrt{2\pi b(r_n)}\bigr)$结合$b(r) = r \, \frac{d}{dr}\frac{rA'(r)}{A(r)}$，在海曼条件下成立。它给出了斯特林公式以及贝尔数和对合的渐近表达式。
- 标准尺度：$[z^n](1 - z)^{-\alpha} \sim n^{\alpha - 1}/\Gamma(\alpha)$。由 Flajolet 与 Odlyzko 的转移定理，平方根奇点给出$n^{-3/2}$。因此$C_n \sim 4^n/(\sqrt\pi n^{3/2})$，$M_n \sim \frac{3\sqrt3}{2\sqrt\pi} 3^n n^{-3/2}$，而有根树满足$h_n \sim C\rho^{-n}n^{-3/2}$，其中$1/\rho \approx 2.9558$。
- 分区数满足$2\sqrt n - 2\log n - 6 \le \log p(n) \le \pi\sqrt{2n/3}$，且满足$\log p(n) \sim \pi\sqrt{2n/3}$。哈代与拉马努金证明了$p(n) \sim e^{\pi\sqrt{2n/3}}/(4\sqrt3 n)$。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $a_n \sim b_n$ | $a_n/b_n$趋近于1当$n \to \infty$ | @sec:acf-exponential-growth |
