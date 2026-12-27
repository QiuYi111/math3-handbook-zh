---
title: 豪斯多夫维数
---

## 豪斯多夫测度与维数 {#sec:chao-hausdorff link=N6}

盒维数用同一尺寸的若干部分覆盖一个集合。豪斯多夫维数（见N6第13章）允许尺寸变化，它是测度论所使用的维数。对于$s \ge 0$和$\eta > 0$设
$$ \mathcal{H}^s_\eta(X) = \inf \Bigl\{ \sum_i (\operatorname{diam} U_i)^s : X \subseteq \bigcup_i U_i , \ \operatorname{diam} U_i \le \eta \Bigr\} , $$
对所有可数覆盖取这个量，并设$\mathcal{H}^s(X) = \lim_{\eta \to 0} \mathcal{H}^s_\eta(X)$，即$s$维豪斯多夫测度。当$s$增大时，$\mathcal{H}^s(X)$在某一值处从$\infty$跃变到$0$，这个值就是豪斯多夫维数$\dim_H X$。

由边长为 $\varepsilon$ 的 $N(\varepsilon)$ 立方体构成的覆盖是下确界中的一个覆盖，其直径为 $\sqrt d \, \varepsilon$。因此，当 $s > \dim_B X$ 时，$\mathcal{H}^s_\eta(X) \le N(\varepsilon) (\sqrt d\, \varepsilon)^s$ 趋于 $0$，且
$$ \dim_H X \le \dim_B X $$
只要盒维数存在。该不等式可以是严格的。可数集对每个$\mathcal{H}^s = 0$都有$s > 0$，所以集合$\{ 0, 1, \frac12, \frac13, \ldots \}$的豪斯多夫维数为$0$，盒维数为$\frac12$。对于像康托尔集这样像集互不相交的相似系统的吸引子，两者一致：$\dim_H C = \log 2 / \log 3$。下界的证明需要在$C$上构造一个质量分布，N6给出了这一内容。

第九章中的马蹄是两个康托尔集的乘积，一个沿稳定方向，一个沿不稳定方向。当马蹄映射在两个条带上仿射时，每个条带由两部分构成，沿一个方向的比例为$r$，沿另一个方向的比例为$q$。这时不变集的两种维数都等于
$$ \frac{\log 2}{\log(1/r)} + \frac{\log 2}{\log(1/q)} , $$
当$r, q < \frac12$时，这小于$2$。对于非仿射的马蹄，速率逐点变化，其维数是平均这些速率的方程的根，这需要用到N6中的测度。
