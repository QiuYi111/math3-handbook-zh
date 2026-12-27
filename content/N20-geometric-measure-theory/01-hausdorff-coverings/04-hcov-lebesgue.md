---
title: 豪斯多夫测度就是体积
---

由N6，测度$\mathcal{H}^n$是$\mathbb{R}^n$上勒贝格测度的常数倍。本节说明这个常数是$1$。等直径不等式给出了“至少”这一半；另一半需要“不浪费”的覆盖。

## 用球填充一个开集

::: lemma lem:hcov-fill (不相交的球填满一个开集)
设$U \subset \mathbb{R}^n$为开集且$\delta > 0$。存在可数个互不相交的闭球$\overline{B}_1, \overline{B}_2, \dots \subset U$，其直径至多为$\delta$，且满足$\big| U \setminus \bigcup_j \overline{B}_j \big| = 0$。
:::

::: proof
*计划.* 有限个互不相交的球可以填满$U$中固定的一部分。剩下的部分仍是开集，因此我们重复这一步。

*第一步.* 设 $0 < |U| < \infty$。取紧集 $K \subset U$，使 $|K| \ge \frac12 |U|$。$K$中的每一点都是 $U$ 中某个开球的球心，这些开球的直径不超过 $\delta$。其中有限个开球覆盖$K$。由@thm:ldiff-vitali-lemma的第1部分，可从中选出一些球$B_1, \dots, B_k$，它们互不相交，且满足$|K| \le 3^n \sum_i |B_i|$。把每个$B_i$换成球心相同、半径为原来一半的闭球。这些闭球互不相交，都在$U$内，总体积至少为$\theta |U|$，其中$\theta = 2^{-n} \cdot 3^{-n} \cdot \tfrac12 > 0$。

*第二步.* 有限个闭球构成闭集，所以$U$剩下的部分$U_1$是开集，且$|U_1| \le (1 - \theta) |U|$。对$U_1$用第一步，再对剩下的$U_2$用第一步，如此继续。至多经过$k$轮，剩余体积为$(1 - \theta)^k |U|$。它趋于$0$，所以所有轮次的球合起来填满$U$，至多差一个零测集。若某一轮剩余部分的测度为$0$，就停止。

*第三步.* 设 $|U| = \infty$。半径为 $k$ 的球的测度为 $0$，因为它介于体积为 $\omega_n (k \pm \varepsilon)^n$ 的球之间。所以除一个零测集外，$U$ 是开集 $U \cap \{ k - 1 < |x| < k \}$ 的不相交并，其中 $k = 1, 2, \dots$。把每个开集都用球填满。
:::

@fig:hcov-fill画出了三轮。数$\theta$很小，但它只依赖于$n$。

::: figure fig:hcov-fill {fig=n20-hcov-fill width=0.95}
一个面积为$3$的开集，形状像字母L，经过一轮、两轮、三轮不重叠圆盘填充后的样子。每一轮中，凡是内部完全落在剩余部分里的网格方块，都放入它的内切圆；每一轮的网格都比上一轮更细。剩余部分的面积每轮都减小。
:::

## 常数是 1

::: theorem thm:hcov-lebesgue (豪斯多夫测度与勒贝格测度)
对于每一个集合$A \subset \mathbb{R}^n$和每一个$\delta \in (0, \infty]$，
$$ \mathcal{H}^n_\delta(A) = \mathcal{H}^n(A) = \mathcal{S}^n(A) = |A| . $$ {#eq:hcov-lebesgue}
:::

::: proof
*下界.* 设有非空集合$U_j$覆盖$A$。由@thm:hcov-isodiametric得$|A| \le \sum_j |U_j| \le \sum_j \omega_n 2^{-n} (\operatorname{diam} U_j)^n$。对所有覆盖取下确界，得$|A| \le \mathcal{H}^n_\delta(A) \le \mathcal{H}^n(A) \le \mathcal{S}^n(A)$，其中末尾用到@prop:hcov-spherical。

*零测集.* 设 $|Z| = 0$。则 $Z$ 包含在一个勒贝格测度为 $0$ 的博雷尔集中，且由@prop:haus-lebesgue-line的第2部分得 $\mathcal{H}^n(Z) = 0$。因此 $\mathcal{S}^n(Z) \le 2^n \mathcal{H}^n(Z) = 0$。

*上界.* 可设 $|A| < \infty$。设 $\varepsilon > 0$，再取开集 $U \supset A$，使 $|U| \le |A| + \varepsilon$。对 $\delta > 0$，取 @lem:hcov-fill 中半径为 $r_j$ 的球 $\overline{B}_j$，并令 $Z$ 为 $U$ 的剩余部分。则
$$ \mathcal{S}^n_\delta(A) \le \mathcal{S}^n_\delta(Z) + \sum_j \omega_n r_j^n = \sum_j |\overline{B}_j| \le |U| \le |A| + \varepsilon . $$
先令 $\delta \to 0$，再令 $\varepsilon \to 0$，得 $\mathcal{S}^n(A) \le |A|$。
:::

这证明了N6所述的内容：没有前面的常数时，$\mathcal{H}^n$等于勒贝格测度的$2^n / \omega_n$倍。特别地，$4/\pi$这个@sec:hcov-opening的数量是覆盖一个面积为$1$的圆盘的所有小集合的下确界。对于$0 \le s < n$，式子@eq:hcov-lebesgue中的第一个等式不成立：一个球具有$\mathcal{H}^s_\infty < \infty$和$\mathcal{H}^s = \infty$。

::: example ex:hcov-square-cover (用圆覆盖单位正方形)
怎样用面积之和接近 $1$ 的圆盘覆盖正方形 $[0, 1]^2$？取一个由小正方形组成的方格网。边长为 $h$ 的每个小方块外接圆面积是 $\frac\pi2 h^2$，所以覆盖所有小方块总共要花 $\frac\pi2 = 1.571$ 的面积。

现在改为在每个小方格里放内切圆。这些圆互不重叠，填满了面积为$\frac\pi4$的那部分，剩下的面积是$1 - \frac\pi4 = 0.215$。在剩余部分上铺一层细得多的网格，同样只对完全落在剩余部分里的小方格放内切圆。经过$k$轮后，剩余的图形面积为$(1 - \frac\pi4)^k$。用最后一层网格覆盖这块剩余图形，并在每个小方格上画外接圆。所有轮次的圆的总面积是$1 + ( \frac\pi2 - 1 ) ( 1 - \frac\pi4 )^k$，误差随网格变细可以任意小。对 $k = 0, 1, 2, 3$，这依次是 $1.571$、$1.122$、$1.026$ 和 $1.006$。
:::

该定理在平面内的子空间中同样成立。设$V \subset \mathbb{R}^n$是维数为$m$的线性子空间。根据@prop:haus-lipschitz，把$V$映射到$\mathbb{R}^m$上的等距映射保持$\mathcal{H}^m$不变，因为把覆盖中各集合与$V$相交不会增大它们的直径。因此，$\mathcal{H}^m$在$V$上就是$m$维勒贝格测度。例如，$\mathbb{R}^n$中一条线段的$\mathcal{H}^1$就是它的长度。

::: check chk:hcov-lebesgue
1. 边长为$1$的正方体，其表面的$\mathcal{H}^2$是多少？这个表面的$\mathcal{H}^3$是多少？
2. 求 $n = 2$ 的证明中的常数 $\theta$。按这个估计，经过多少轮后，剩余部分会小于 $|U|$ 的一半？
3. @thm:hcov-lebesgue的证明中，哪里使用了等直径不等式，哪里使用了维塔利引理？
:::
