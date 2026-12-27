---
title: 本章小结
---

- 当每一个重新排列都具有相同的分布时，变量是可交换的（@def:perm-exchangeable）。一个独立同分布样本是可交换的，且对于连续分布，其秩在所有$n!$排列上服从均匀分布（@thm:perm-ranks-uniform）。因此，秩统计量在连续分布下的零分布对所有连续分布都相同（@def:perm-rank）。
- 符号检验统计高于$m_0$的数值，它在$H_0$下服从$\operatorname{Bin}(n, \frac12)$（@def:perm-sign-test）。它只需中位数；顺序统计量给出中位数的置信区间，置信水平由精确二项分布给出（@prop:perm-sign-interval）。离散的零假设分布可选的显著性水平较少（@pit:perm-discrete-level）。
- 符号秩统计量$W^+$将正向$X_i$（@def:perm-signed-rank）的大小秩$|X_i|$相加。对于关于0对称的分布，其生成函数为$2^{-n} \prod_k (1 + z^k)$（@thm:perm-signed-rank-null），均值为$\frac{n(n+1)}{4}$，方差为$\frac{n(n+1)(2n+1)}{24}$（@prop:perm-signed-rank-moments）。霍奇-莱曼估计是沃尔什平均值的中位数（@def:perm-hodges-lehmann）。
- 秩和统计量$W$将一个样本在合并样本中的秩相加，再$W = U + \frac{n(n+1)}{2}$与$U$配对数$X_i < Y_j$（@def:perm-rank-sum,@prop:perm-u-pairs）相乘。其零假设的分布来自一个递推关系（@alg:perm-rank-sum-null），均值为$\frac{n(N+1)}{2}$，方差为$\frac{mn(N+1)}{12}$（@prop:perm-rank-sum-moments）。
- 排列检验将统计量与数据的所有重排所对应的值进行比较（@def:perm-permutation-test）。当数据在$H_0$下可交换时，该检验具有精确的显著性水平（@thm:perm-exact-level）。蒙特卡洛p值$\frac{1 + \#\{b : T_b \ge t\}}{B + 1}$对每一个$B$（@alg:perm-monte-carlo、@prop:perm-monte-carlo-valid）均保持显著性水平。分布不一致会破坏可交换性（@pit:perm-unequal-spread）。
- Kruskal-Wallis 统计量$H$比较$k$组的平均秩，且在$\chi^2(k-1)$下接近$H_0$（@def:perm-kruskal-wallis,@prop:perm-kruskal-wallis-limit）。Spearman 的$\rho_s$与Kendall 的$\tau$衡量单调关系（@def:perm-spearman,@eq:perm-spearman-d），坐标置换可检验独立性。
- 柯尔莫哥洛夫-斯米尔诺夫统计量$D_n$是$F_n$与$F_0$之间的最大距离（@def:perm-ks）。其零假设分布不依赖于连续的$F_0$（@thm:perm-ks-distribution-free），且$\sqrt n \, D_n$趋近于柯尔莫哥洛夫分布（@eq:perm-kolmogorov）。估计参数会改变该分布（@pit:perm-ks-estimated）。两样本统计量$D_{m,n}$是一个秩统计量。
- 渐近相对效率是两个检验为相同功效所需样本量的极限比值（@def:perm-are）。符号检验对正态数据的渐近相对效率为$\frac{2}{\pi} = 0.637$（@prop:perm-are-sign），而威尔科克森检验的渐近相对效率为$\frac{3}{\pi} = 0.955$（@eq:perm-are-wilcoxon）。威尔科克森检验的效率永远不会低于$0.864$（@thm:perm-hodges-lehmann-bound），在重尾分布情况下表现更优。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $W^{+}$ | 符号秩统计量，正值$X_i$的绝对值$\lvert X_i \rvert$的秩之和 | @sec:perm-signed-rank |
| $\rho_{s}$ | 斯皮尔曼秩相关，两个坐标的秩之间的相关 | @sec:perm-kruskal |
| $D_{m,n}$ | 两样本柯尔莫哥洛夫-斯米尔诺夫统计量，两个经验分布函数之间的最大距离 | @sec:perm-ks |
