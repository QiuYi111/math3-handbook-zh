---
title: 本章小结
---

- 变分$|Du|(U)$是向量场（@def:fper-bv）的上确界。它是向量测度$Du$的总变分（@prop:fper-derivative）。$E$的周长是$1_E$的变分（@def:fper-perimeter），对于利普希茨边界，它等于面积（@prop:fper-lipschitz）。
- 周长是下半连续的（@prop:fper-semicontinuous）。极限可能损失周长，就像像素集那样，但绝不会增加周长。
- 光滑函数能逼近一个BV函数，且变分收敛（@thm:fper-approximation）。球内周长有界的集合具有收敛的子列（@thm:fper-compactness）。
- $u$的变化等于其超水平集周长的积分（@thm:fper-coarea）。因此，光滑集合可以近似任意有限测度和周长的集合（@cor:fper-smooth-sets）。
- 对于 $n \ge 2$，球的较小部分至多具有测度 $(C(n) P(E; B))^{n/(n-1)}$（@thm:fper-relative）。
- 在减少边界上的某点，两侧均有正密度（@lem:fper-density），且吹胀后趋于半空间。减少边界是可测的，且$|D1_E| = \mathcal{H}^{n-1} \llcorner \partial^*E$（@thm:fper-degiorgi）。
- 还原边界、密度点$\frac12$和本质边界在$\mathcal{H}^{n-1}$（@thm:fper-federer）中几乎处处相同。这给出了高斯-格林公式（@cor:fper-gauss-green）。
- 并集与交集的周长至多为$P(E) + P(F)$（@prop:fper-union）。
- 在有界开集外部数据固定时，存在周长最小的集合（@thm:fper-plateau）。在网格上，它对应最小割（@alg:fper-min-cut）。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $Du$ | 函数$u$的有界变差导数，向量测度 | @sec:fper-definition |
| $\lvert Du \rvert(V)$ | 在开集 $V$ 中 $u$ 的变化 | @sec:fper-definition |
| $P(E; U)$ | 开集 $U$中一个集合的周长 $E$，且 $P(E)$对 $U = \mathbb{R}^n$ | @sec:fper-definition |
| $\nu_E$ | 一个集合的外法向量 $E$ | @sec:fper-reduced |
| $\partial^*E$ | 一个集合的简化边界 $E$ | @sec:fper-reduced |
| $E^{(t)}$ | 密度点的集合 $t$  of a set $E$ | @sec:fper-gauss-green |
| $\partial^eE$ | 一个集合的本质边界 $E$ | @sec:fper-gauss-green |
