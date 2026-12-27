---
title: 对比与多重比较
---

$F$检验说明肥料之间存在差异，但无法指出是哪些肥料。兰兰的四种肥料由两种成分构成：A不含任何成分，B含氮，C含钾，D同时含氮和钾。她希望了解氮的作用、钾的作用，以及六组两两之间的差异。每一项都是各组均值的线性组合。

## 对比

::: definition def:anova-contrast (对比)
组均值的**对比**为 $\psi = \sum_i c_i\mu_i$，其中 $\sum_i c_i = 0$。其估计为 $\hat\psi = \sum_i c_i\overline{Y}_{i\cdot}$。
:::

::: lean def:anova-contrast
:::

由于$\sum_i c_i = 0$，对比不依赖于$\mu$：$\psi = \sum_i c_i\alpha_i$。差值$\mu_2 - \mu_1$是取$c = (-1, 1, 0, 0)$的对比，氮的作用$\frac12(\mu_B + \mu_D) - \frac12(\mu_A + \mu_C)$也是对比。各组的均值相互独立，方差为$\frac{\sigma^2}{n_i}$，因此$\hat\psi$是无偏的，其方差为$\sigma^2\sum_i \frac{c_i^2}{n_i}$。

::: proposition prop:anova-contrast-interval (一个对比的区间)
在@def:anova-one-way-model模型下，结合$s^2 = \operatorname{MSW}$，
$$ T = \frac{\hat\psi - \psi}{s\sqrt{\sum_i c_i^2/n_i}} \sim t(N - k) , $$
且$\hat\psi \pm t_{N-k,\alpha/2}\, s\sqrt{\sum_i c_i^2/n_i}$是$\psi$在水平$1 - \alpha$下的置信区间。
:::

::: proof
$\hat\psi$是正态组均值的线性函数，因此$U = \frac{\hat\psi - \psi}{\sigma\sqrt{\sum_i c_i^2/n_i}} \sim \mathcal{N}(0, 1)$。由@thm:anova-f-null，$V = \frac{(N - k)s^2}{\sigma^2} \sim \chi^2(N - k)$，且$V$与各组均值独立，因此也与$U$独立。于是$T = \frac{U}{\sqrt{V/(N - k)}}$服从@def:sdist-t中的$t(N - k)$分布。
:::

::: lean prop:anova-contrast-interval
:::

## 正交对比

两个对比$c$和$d$在$\sum_i \frac{c_id_i}{n_i} = 0$时是正交的。当组大小相等时，这便是$c$和$d$的通常正交性。

::: proposition prop:anova-orthogonal-contrasts (正交对比分解平方和)
在正态模型中：

1. 两个正交对比的估计是独立的；
2. 如果$c^{(1)}, \ldots, c^{(k-1)}$是两两正交的对比，则$\operatorname{SSB} = \sum_{l=1}^{k-1} \operatorname{SS}_l$成立，且$\operatorname{SS}_l = \frac{\hat\psi_l^2}{\sum_i (c^{(l)}_i)^2/n_i}$。
:::

::: proof
对于对比$c$，设$\mathbf{v}_c$为$\mathbb{R}^N$中的向量，每组$i$的位置上取$\frac{c_i}{n_i}$。则$\hat\psi_c = \mathbf{v}_c^{\mathsf T}\mathbf{Y}$。向量$\mathbf{v}_c$在每组内为常数，因此属于$V_T$；又因$\mathbf{v}_c^{\mathsf T}\mathbf{1} = \sum_i c_i = 0$，它也属于@thm:anova-f-null证明中的空间$L$。另外$\mathbf{v}_c^{\mathsf T}\mathbf{v}_d = \sum_i \frac{c_id_i}{n_i}$。

1. $\operatorname{Cov}(\hat\psi_c, \hat\psi_d) = \sigma^2\mathbf{v}_c^{\mathsf T}\mathbf{v}_d = 0$。这对量服从正态分布，因此估计量相互独立（@thm:sdist-mvn-independence）。
2. $\operatorname{SS}_l = \frac{(\mathbf{v}_l^{\mathsf T}\mathbf{Y})^2}{\lVert\mathbf{v}_l\rVert^2}$ 是 $\mathbf{Y}$ 在 $\mathbf{v}_l$ 所在直线上的投影的平方长度。向量 $k - 1$ 与 $\mathbf{v}_l$ 正交，并张成维度为 $k - 1$ 的子空间 $L$。因此，$\operatorname{SS}_l$ 的和等于在 $L$ 上的投影的平方长度，即 $\operatorname{SSB}$。
:::

::: lean prop:anova-orthogonal-contrasts
:::

::: example ex:anova-factorial-contrasts (氮和钾肥)
利用$n_i = 5$和$s^2 = 3$，取三个正交对比
$$ \text{nitrogen: } \tfrac12(-1, 1, -1, 1), \qquad \text{potash: } \tfrac12(-1, -1, 1, 1), \qquad \text{both: } \tfrac12(1, -1, -1, 1) . $$
估计值为$\hat\psi = 4$、1 和 0 千克，每个的标准误为$\sqrt{3 \cdot 1/5} = 0.775$。平方和分别为$\frac{16}{0.2} = 80$、5 和 0，它们相加得$\operatorname{SSB} = 85$。氮素在 16 个自由度上具有$t = 5.16$。钾素具有$t = 1.29$，两种成分不发生交互作用。每个平方和有 1 个自由度，并提供各自的$F$检验。
:::

## 许多对比同时存在

每个@prop:anova-contrast-interval区间具有水平$1 - \alpha$，但它们的集合并不具备。三种方法可以给出同时成立的区间。

*Bonferroni。* 对于事先确定的$m$个对比，用$t_{N-k,\alpha/(2m)}$代替$t_{N-k,\alpha/2}$。由@prop:cint-bonferroni，这一族检验的水平至少为$1 - \alpha$。

*Tukey。* 对于等组样本量$n$下全部$\binom{k}{2}$个均值差，使用学生化极差分布。设$Z_1, \ldots, Z_k$相互独立，服从$\mathcal{N}(0, 1)$，$V \sim \chi^2(\nu)$与它们独立。则$Q = \frac{\max_i Z_i - \min_i Z_i}{\sqrt{V/\nu}}$服从参数为$k$和$\nu$的学生化极差分布，$q_{k,\nu,\alpha}$是它的上侧$\alpha$分位点。

::: proposition prop:anova-tukey (Tukey 的区间) {lean="none: the quantile of the studentized range is defined by this law; the module has no law of the studentized range"}
对于正态模型下$k$组、每组$n$个单位，设$s^2 = \operatorname{MSW}$，$\nu = k(n - 1)$，
$$ \mathbb{P}\Big(|(\overline{Y}_{i\cdot} - \overline{Y}_{j\cdot}) - (\mu_i - \mu_j)| \le q_{k,\nu,\alpha}\frac{s}{\sqrt n} \text{ for all } i < j\Big) = 1 - \alpha . $$
:::

::: proof
设$Z_i = \frac{\sqrt n(\overline{Y}_{i\cdot} - \mu_i)}{\sigma}$相互独立，服从$\mathcal{N}(0, 1)$；又设$V = \frac{\nu s^2}{\sigma^2} \sim \chi^2(\nu)$，由@thm:anova-f-null知它与前者独立。$|Z_i - Z_j|$中的最大值为$\max_i Z_i - \min_i Z_i$。因此，所有不等式恰好当$Q \le q_{k,\nu,\alpha}$时成立。
:::

$Q$的分布没有闭式表达。它的分布函数是二重积分，由数表和程序数值计算。这些区间称为**Tukey方法**。当$k = 4$且$\nu = 16$时，$q_{4,16,0.05} = 4.046$。

*Scheffé。* 可以同时处理全部对比，甚至是看过数据后才选定的对比，这就是**Scheffé方法**。

::: theorem thm:anova-scheffe (Scheffé区间)
在正态模型下，设$s^2 = \operatorname{MSW}$，$S^2 = (k - 1)F_{k-1,N-k,\alpha}$，
$$ \mathbb{P}\Big(|\hat\psi_c - \psi_c| \le S\, s\sqrt{\textstyle\sum_i c_i^2/n_i} \text{ for every contrast } c\Big) = 1 - \alpha . $$
:::

::: proof
设$D_i = \overline{Y}_{i\cdot} - \mu_i$，$\overline{D} = \frac1N\sum_i n_iD_i$。由于$\sum_i c_i = 0$，有$\hat\psi_c - \psi_c = \sum_i c_iD_i = \sum_i \frac{c_i}{\sqrt{n_i}} \cdot \sqrt{n_i}(D_i - \overline{D})$。由柯西-施瓦茨不等式（@thm:cauchy-schwarz），
$$ (\hat\psi_c - \psi_c)^2 \le \Big(\sum_i \frac{c_i^2}{n_i}\Big) \sum_i n_i(D_i - \overline{D})^2 , $$
等号在$c_i = n_i(D_i - \overline{D})$时成立，而这是一个对比。所以
$$ \max_c \frac{(\hat\psi_c - \psi_c)^2}{s^2\sum_i c_i^2/n_i} = \frac{\sum_i n_i(D_i - \overline{D})^2}{s^2} = (k - 1)F^* , $$
其中$F^*$是数据$Y_{ij} - \mu_i$的$F$统计量。这些数据服从所有效应为0的模型，并且$\operatorname{SSW}$相同。由@thm:anova-f-null，$F^* \sim F(k - 1, N - k)$。每个区间都成立，恰好当$F^* \le F_{k-1,N-k,\alpha}$时。
:::

::: lean thm:anova-scheffe
:::

@fig:anova-scheffe给出了三个组的证明图示。这个证明还表明：$F$检验拒绝$H_0$，恰好当某个对比的Scheffé区间不含0时。

::: figure fig:anova-scheffe {fig=p2-anova-scheffe width=0.6}
$k = 3$组的Scheffé界。各对比构成一个平面，每个统计量$\frac{\hat\psi_c - \psi_c}{\sigma\sqrt{\sum_i c_i^2/n_i}}$是向量$\mathbf{w}$在方向$c$上的投影。所有投影都不超过$\lVert\mathbf{w}\rVert$，而$\lVert\mathbf{w}\rVert^2$服从$\chi^2(2)$。半径为$\sqrt{\chi^2_{2,0.05}} = 2.45$的圆同时界定了所有方向。
:::

::: example ex:anova-lan-pairs (兰兰的六个差值)
差值的标准误为$s\sqrt{2/5} = 1.095$千克。95%区间的半宽为：无校正时$t_{16,0.025} \cdot 1.095 = 2.32$，Bonferroni法（$m = 6$）为$3.30$，Tukey法为$\frac{4.046}{\sqrt2} \cdot 1.095 = 3.13$，Scheffé法为$\sqrt{3 \cdot 3.239} \cdot 1.095 = 3.41$。差值$B - A = 4$、$D - A = 5$和$D - C = 4$超过上述所有值。$B - C = 3$仅在无校正时显著（@fig:anova-contrasts）。
:::

::: figure fig:anova-contrasts {fig=p2-anova-contrasts width=1}
兰兰的均值六个差值及其95%区间：每组从左到右依次为不校正$t$、Bonferroni、Tukey和Scheffé。竖线表示0。对于均值对，Tukey区间是三种同时方法中最短的。
:::

对于均值对，Tukey方法是三种方法中最好的。对于事先固定、数量较少的对比，Bonferroni方法更优。Scheffé方法为它的通用性付出代价，但它是三种方法中唯一允许看过数据后再选定对比的方法。

::: example ex:anova-lan-holm (六个配对上的Holm方法)
如果兰兰只需要检验而不需要区间，那么@alg:hyt-holm的Holm方法拒绝的比Bonferroni方法多，同时保持族系错误率水平。16个自由度下，六个$t$统计量的双侧p值为：$D - A$是0.0003，$B - A$和$D - C$是0.0022，$B - C$是0.015，$C - A$和$D - B$是0.37。Holm按顺序将它们与$\frac{0.05}{6}$、$\frac{0.05}{5}$、$\frac{0.05}{4}$、$\frac{0.05}{3}$和$\frac{0.05}{2}$比较。前四个低于各自的界限，$0.37 > 0.025$使该过程停止。所以Holm还发现了$B - C$，而@ex:anova-lan-pairs的区间没有发现它。代价是Holm对每个差值都不给出区间。
:::

::: pitfall pit:anova-data-snooping (看过数据后再选定的对比)
兰兰看到$B$和$D$较高，便用普通的$t$区间检验$\frac12(\mu_B + \mu_D) - \frac12(\mu_A + \mu_C)$。这个对比是因为值大才被选出的，所以它的区间覆盖率低于所声称的覆盖率。对于从数据中发现的对比，应使用Scheffé区间。
:::

::: check chk:anova-contrasts
1. $c = (1, 1, -2)$是否是对比？当$n_1 = n_2 = n_3$时，它是否与$(1, -1, 0)$正交？
2. 设$k = 3$，$n_i = 4$，$s^2 = 2$，求$\hat\mu_1 - \hat\mu_2$的标准误。
3. 用$k = 4$和$N - k = 16$，$t_{16,0.05/12} = 3.008$与$\sqrt{3F_{3,16,0.05}} = 3.117$中哪个乘数更大？哪种方法使用了它？
:::
