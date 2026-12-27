---
title: 随机特征
---

精确核方法要存储$n \times n$的Gram矩阵，当$n = 10^5$时有$10^{10}$个条目。对$D$个特征使用线性方法，代价约为$n D^2$次运算和$n D$个数。本节为高斯核构建随机特征$z(x) \in \mathbb{R}^D$，满足$\langle z(x), z(y) \rangle \approx k(x, y)$，并给出误差上界。

## Bochner定理

若在$\mathbb{R}^p$上的核满足$k(x, y) = \kappa(x - y)$，其中$\kappa$是一个函数，则称它是平移不变的，高斯核就是如此。这类核是余弦的平均。

::: proposition prop:krn-bochner (博chner) {lean="none: Mathlib has the characteristic functions of measures, but not the theorem of Bochner that every continuous positive definite function is one"}
设$\kappa \colon \mathbb{R}^p \to \mathbb{R}$连续且为偶函数，且满足$\kappa(0) = 1$。那么$k(x, y) = \kappa(x - y)$是正定核，当且仅当存在$\mathbb{R}^p$上的概率分布$P$，使得对$w \sim P$有$\kappa(\delta) = \mathbb{E} \cos \langle w, \delta \rangle$。
:::

Bochner于1932年证明了该定理[@bochner1932]。对宽度为$\sigma$的高斯核，$P$是均值为0、协方差为$\sigma^{-2} I$的正态分布。我们直接证明这一情形。若$w$服从这个分布，则$\langle w, \delta \rangle$是均值为0、方差为$s^2 = \lVert \delta \rVert^2 / \sigma^2$的正态分布，因此与$s Z$同分布，其中$Z$为标准正态变量。偶次矩为$\mathbb{E} Z^{2m} = (2m)! / (2^m m!)$，而余弦的级数给出
$$ \mathbb{E} \cos(s Z) = \sum_{m \ge 0} \frac{(-1)^m s^{2m} \, \mathbb{E} Z^{2m}}{(2m)!} = \sum_{m \ge 0} \frac{(-s^2 / 2)^m}{m!} = e^{-s^2/2} = \exp\Big( -\frac{\lVert \delta \rVert^2}{2 \sigma^2} \Big) . $$ {#eq:krn-cos-normal}
和与期望可以交换，因为项的绝对值之和为$\cosh(s Z)$，其具有有限的均值。

## 随机傅里叶特征

::: definition def:krn-random-features (随机傅里叶特征)
设$\sigma > 0$和$D \ge 1$。在$\mathbb{R}^p$上从均值为0、协方差为$\sigma^{-2} I$的正态分布中独立抽取$w_1, \dots, w_D$，在$[0, 2\pi)$上独立均匀地抽取$b_1, \dots, b_D$，且与$w_j$相互独立。$x \in \mathbb{R}^p$的**随机傅里叶特征**为
$$ z(x) = \sqrt{2 / D} \, \big( \cos(\langle w_1, x \rangle + b_1), \dots, \cos(\langle w_D, x \rangle + b_D) \big) . $$
:::

::: lean def:krn-random-features
:::

::: theorem thm:krn-random-features (对固定一对点的随机特征) {lean="none: this library has only the average over the phase, not the mean over the frequencies and the tail bound"}
设$k$为宽度为$\sigma$的高斯核，且固定$x, y \in \mathbb{R}^p$。则$\mathbb{E} \langle z(x), z(y) \rangle = k(x, y)$，对每个$\varepsilon > 0$
$$ \mathbb{P}\big( |\langle z(x), z(y) \rangle - k(x, y)| \ge \varepsilon \big) \le 2 \exp(-D \varepsilon^2 / 8) . $$
:::

::: proof
用$X_j = 2 \cos(\langle w_j, x \rangle + b_j) \cos(\langle w_j, y \rangle + b_j)$写出$\langle z(x), z(y) \rangle = \frac1D \sum_j X_j$。根据规则$2 \cos u \cos v = \cos(u - v) + \cos(u + v)$，
$$ X_j = \cos \langle w_j, x - y \rangle + \cos\big(\langle w_j, x + y \rangle + 2 b_j\big) . $$
对每个固定的$c$，$\cos(c + 2 b)$在$b$上关于$[0, 2\pi)$的平均值为0，因为积分覆盖了两个完整周期。因此第二项的平均值为0；由@eq:krn-cos-normal（取$\delta = x - y$）可知，第一项的平均值为$k(x, y)$。各$X_j$相互独立，均值为$k(x, y)$，取值在$[-2, 2]$内。由 Hoeffding 不等式（@thm:hoeffding）（取$b - a = 4$）可得界$2 \exp(-2 D \varepsilon^2 / 16)$。
:::

一对样本的误差界限要求$D \ge 8 \ln(2/\delta) / \varepsilon^2$以至少$1 - \delta$的概率达到误差$\varepsilon$。对所有$n^2$对数据应用并集界限，则要求$D \ge 8 \ln(2 n^2 / \delta) / \varepsilon^2$，其增长仅依赖于$\ln n$。Rahimi 和 Recht 证明了对一组样本的所有配对同时成立的界限[@rahimi2007]。对于直径为$\operatorname{diam} M$的紧集$M \subset \mathbb{R}^p$，以及$\sigma_p^2 = \mathbb{E} \lVert w \rVert^2 = p / \sigma^2$，
$$ \mathbb{P}\Big( \sup_{x, y \in M} |\langle z(x), z(y) \rangle - k(x, y)| \ge \varepsilon \Big) \le 2^8 \Big( \frac{\sigma_p \operatorname{diam} M}{\varepsilon} \Big)^2 \exp\Big( -\frac{D \varepsilon^2}{4 (p + 2)} \Big) . $$
我们陈述这个界限，不作证明。

::: algorithm alg:krn-rff (随机傅里叶特征)
宽度 $\sigma$，特征数量 $D$，一个随机种子，点 $x_1, \dots, x_n$。
1. 对于$j = 1, \dots, D$：抽取$w_j$，其各坐标独立，且均为标准差为$1/\sigma$的正态分布；然后取$b_j$，使其在$[0, 2\pi)$上均匀分布。
2. 对每个点：$z(x_i) \leftarrow \sqrt{2/D} \, (\cos(\langle w_j, x_i \rangle + b_j))_{j = 1, \dots, D}$
3. 在各行$z(x_i)$上运行线性方法
:::

```go file=examples/C5/kernel/rff.go region=krn-rff
for i, x := range X {
    Z[i] = make([]float64, D)
    for j, w := range f.W {
        Z[i][j] = c * math.Cos(Linear(w, x)+f.B[j])
    }
}
```

@fig:krn-features沿过原点的直线绘制了$k(x, 0)$的估计值，宽度为1，考察三种特征数（种子 20261225）。在环上的300个点中，所有$300^2$对的最大误差为：0.916（$D = 10$）、0.327（$D = 100$）、0.095（$D = 1000$）和0.034（$D = 10\,000$）。$D$每增大十倍，误差约缩小为原来的 1/$\sqrt{10}$，与理论界限的预测一致。

::: figure fig:krn-features {fig=c5-krn-features width=0.95}
宽度为1的高斯核函数在$k(x, 0) = e^{-t^2/2}$、$x = (t, 0)$和$0 \le t \le 4$处的值，以及其估计值$\langle z(x), z(0) \rangle$（种子为20261225）。当特征数为10时，估计值降至约$-0.85$。当特征数为100时，估计值比曲线高0.07至0.13，而当特征数为1000时，估计值与曲线相差仅0.05以内。
:::

@exr:krn-tumour-cv比较了随机特征与精确核在肿瘤数据上的表现。本卷第10章研究了用高斯矩阵$G$实现的随机投影$x \mapsto G x$（@def:jll-random-projection）。上面讲的特征，是这种投影之后再平移并取余弦。两章都先用指数尾界控制每一对的误差，再像@thm:jll-lemma那样对所有配对取并集界，所以维数随$\ln n$增长。

::: check chk:krn-random-features
1. 为何相位$b_j$必须是随机的？当所有$b_j = 0$时，求$\mathbb{E} \langle z(x), z(y) \rangle$。
2. 一对的界限要求$\varepsilon = 0.05$和$\delta = 0.01$各提供多少个特征？
3. $\langle z(x), z(x) \rangle$的平均值是多少？它能不同于1吗？
:::
