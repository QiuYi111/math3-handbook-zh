---
title: 本章小结
---

- 距离$d(t)$是所有起点到$\pi$的总变差距离中的最大值。两个起点之间的距离$\bar d(t)$是次可乘的，因此低于$\frac12$的层级控制所有更低的层级（@prop:mixt-submultiplicative，@eq:mixt-levels）。
- 懒散版本的链以至少$\frac12$的概率停留在原处。它是非周期的，且可逆链没有负特征值（@def:mixt-lazy，@lem:mixt-eigenvalues-range）。
- 如果两条链从时刻$T_{x, y}$起一致，那么$d(t) \le \max \mathbb{P}(T_{x, y} > t)$（@thm:mixt-coupling-bound）。循环图上的懒散游走需要$n^2$量级的步数，而超立方体上的懒散游走至多需要$n \log n + O(n)$步（@prop:mixt-cycle，@prop:mixt-hypercube）。
- 在强平稳时间，状态服从平稳分布，且与时间无关。它的尾部界定了分离距离，并由此得到$d(t)$（@thm:mixt-sst-bound）。
- 顶部随机洗牌大约需要$n \log n$步（@prop:mixt-top-to-random）。穿插洗牌及其逆操作以相同速度混合，根据生日界限，13次穿插洗牌足以对52张牌完成混合（@lem:mixt-inverse，@prop:mixt-riffle-sst）。
- 巴耶与迪亚科尼斯的公式给出了精确的距离：8次洗牌使其低于 $\frac14$（@prop:mixt-bayer-diaconis）。
- 对于可逆的非周期链，$t_{\mathrm{mix}}(\varepsilon)$介于$t_{\mathrm{rel}} - 1$和$t_{\mathrm{rel}}$之间，至多相差因子$\log \frac{1}{2 \varepsilon}$和$\log \frac{1}{\varepsilon \pi_{\min}}$（@thm:mixt-spectral-bounds）。
- 一条链很少离开的集合使其移动缓慢，而对于可逆链，有$\frac12 \Phi_*^2 \le \gamma \le 2 \Phi_*$（@prop:mixt-bottleneck，@thm:mixt-cheeger）。具有两个分离模式的Metropolis链是一个例子。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $d(t)$ | $X_t$的分布到$\pi$的最大距离 | @sec:mixt-distance |
| $\bar d(t)$ | 两个起点的分布之间的最大距离 | @sec:mixt-distance |
| $t_{\mathrm{mix}}(\varepsilon)$ | 层级$\varepsilon$上的混合时间 | @sec:mixt-distance |
| $T_{x, y}$ | 两条链从此时起一致的时刻 | @sec:mixt-coupling |
| $\tau$ | 一个强平稳时间 | @sec:mixt-sst |
| $s(t)$ | 分离距离 | @sec:mixt-sst |
| $a(n, r)$ | 含$r$个上升序列的$n$张牌排列数 | @sec:mixt-riffle |
| $\langle f, g \rangle_\pi$ | 函数在权重$\pi$下的内积 | @sec:mixt-spectral |
| $\lambda_j$ | $P$按递减顺序排列的特征值 | @sec:mixt-spectral |
| $\gamma, \gamma_*$ | 谱间隙与绝对谱间隙 | @sec:mixt-spectral |
| $t_{\mathrm{rel}}$ | 松弛时间$1/\gamma_*$ | @sec:mixt-spectral |
| $\pi_{\min}$ | $\pi$的最小值 | @sec:mixt-spectral |
| $Q(A, B)$ | 从$A$到$B$的稳态流动 | @sec:mixt-conductance |
| $\Phi(A)$ | 一组态的电导 | @sec:mixt-conductance |
| $\Phi_*$ | 链的电导 | @sec:mixt-conductance |
| $\mathcal{E}(f)$ | 一个平稳步骤中$f$的均方变化的一半 | @sec:mixt-conductance |
