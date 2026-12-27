---
title: 本章小结
---

- 设$R$为有限集的一个随机子集，$A_i$为事件$B_i \subseteq R$，$\mu$和$\Delta$分别为均值和依赖有序对上的和。则$\prod_i (1 - \mathbb{P}(A_i)) \le \mathbb{P}(\text{no } A_i) \le e^{-\mu + \Delta/2}$。下界是哈里斯不等式，上界是贾森不等式。
- 若$\Delta \ge \mu > 0$，扩展形式得$\mathbb{P}(\text{no } A_i) \le e^{-\mu^2/(2\Delta)}$。两式联立得$\exp(-\frac12 \min(\mu, \mu^2/\Delta))$对所有$\mu > 0$成立。
- $G(n, p)$不含三角形的概率是$e^{-(1 + o(1))\mu}$，当$p n^{1/2} \to 0$且$p > 0$，最多为$e^{-n^2 p/36}$，当$3(n - 3)p^2 \ge 1$。
- 布伦筛法用$S_r = \mathbb{E}\binom{X}{r}$的交错部分和给出$\mathbb{P}(X = 0)$的界。若对每个$r$都有$S_r \to \lambda^r/r!$，则$X$依分布收敛于均值为$\lambda$的泊松分布。这就给出了严格平衡图在其阈值处副本数的泊松极限，以及$G(n, (\ln n + c)/n)$中孤立顶点数的泊松极限。
- 对所有足够大的$n$，$\mathbb{P}(\omega(G(n, 1/2)) < k_0 - 3) \le \exp(-n^2/(6(2\log_2 n + 1)^8))$成立。第三章的二阶矩给出的界仅随$n$的幂衰减。
- 博尔鲍斯定理：$\chi(G(n, 1/2)) = (1 + o(1))\, n/(2\log_2 n)$以高概率成立。上界从每组$n/\log_2^2 n$个顶点中移除一个大小接近$2\log_2 n$的独立集，所用的是下尾估计和并集界。
- 一个在$[n]$中密度为$p$的随机子集，当$p \le 1/(3\sqrt{n})$时不包含$3$项等差数列的概率为$e^{-\Theta(p^3 n^2)}$，当$1/(3\sqrt{n}) \le p \le 1/2$时该概率为$e^{-\Theta(np)}$。
- 贾森不等式界定了计数的下尾。三角形数量的上尾行为则不同。对于$p = n^{-a}$与$0 < a < 1$，其指数的阶$n^2 p^2 \ln n$于2012年被发现。

## 记号

| 记号 | 含义 | 小节 |
| --- | --- | --- |
| $i \sim j$ | 集合$B_i$和$B_j$相交，其中$i \ne j$ | @sec:jsn-opening |
| $\mu$ | 事件$A_i$的概率之和 | @sec:jsn-opening |
| $\Delta$ | 对所有满足$i \sim j$的有序对$\mathbb{P}(A_i \cap A_j)$求和 | @sec:jsn-opening |
| $S_r$ | 二项式系数$X$除以$r$的平均值 | @sec:jsn-poisson |
| $\omega(G)$ | 图$G$的团数 | @sec:jsn-clique |
| $\alpha(G)$ | 图$G$的独立数 | @sec:jsn-clique |
| $\chi(G)$ | 图$G$的色数 | @sec:jsn-chromatic |
