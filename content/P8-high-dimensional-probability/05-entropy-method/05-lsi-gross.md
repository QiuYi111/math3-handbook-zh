---
title: 对数Sobolev不等式
---

由@thm:lsi-tensorization中关于单个随机符号的不等式，可以得到立方体上的一个不等式。然后，中心极限定理把它推广到高斯空间。

::: lemma lem:lsi-two-points (一个随机符号) {lean="none: planned; not in Mathlib"}
设$\varepsilon_1$为一个随机符号且$f : \{-1, 1\} \to \mathbb{R}$。则
$$ \operatorname{Ent}\big( f(\varepsilon_1)^2 \big) \le \tfrac12 \big( f(1) - f(-1) \big)^2 . $$ {#eq:lsi-two-points}
:::

这是关于两个实数的陈述（@exr:lsi-two-points）。@fig:lsi-two-points画出了两边的曲线。当两个数值很接近时，两边在二阶上相同。

::: figure fig:lsi-two-points {fig=p8-lsi-two-points width=0.75 panels=1}
@eq:lsi-two-points的两边，其中$f(x) = 1 + sx$：熵（实线）和上界$2s^2$（虚线）。在$s = 1$处，$f$的一个取值是$0$，两边分别是$2 \log 2 = 1.386$和$2$（圆点）。
:::

::: theorem thm:lsi-cube (立方体上的对数Sobolev不等式) {lean="none: rests on lem:lsi-two-points"}
对每个$f : \{-1, 1\}^n \to \mathbb{R}$
$$ \operatorname{Ent}\big( f(\varepsilon)^2 \big) \le \frac12 \sum_{i=1}^n \mathbb{E} \big( f(\varepsilon) - f(\varepsilon^{(i)}) \big)^2 . $$ {#eq:lsi-cube}
:::

::: proof
除$\varepsilon_i$外，固定其他所有符号。引理说明：$\operatorname{Ent}^{(i)}(f(\varepsilon)^2) \le \frac12 (f(\varepsilon) - f(\varepsilon^{(i)}))^2$。右边对$\varepsilon_i$的两个取值都相同。取平均，对$i$求和，再用@thm:lsi-tensorization。
:::

::: theorem thm:lsi-gauss (高斯空间中的对数Sobolev不等式) {lean="none: not in Mathlib"}
设$f : \mathbb{R}^n \to \mathbb{R}$连续可微，且$f(g)$与$\lvert \nabla f(g) \rvert$为平方可积函数。则
$$ \operatorname{Ent}\big( f(g)^2 \big) \le 2 \, \mathbb{E} \lvert \nabla f(g) \rvert^2 . $$ {#eq:lsi-gauss}
:::

这是**格罗斯的对数Sobolev不等式**。它比仅对方差给出界限更能说明$f(g)$的大小：如果右边有限，则$f(g)^2 \log f(g)^2$是可积的。@fig:lsi-clt展示了从立方空间到高斯空间的过渡。

::: figure fig:lsi-clt {fig=p8-lsi-clt width=1.0 panels=2}
这是$f(x) = 1 + \sin x$作为$m$个随机符号的归一化和$S_m$时的函数。左图：$f$的图像及它在$S_{16}$的$17$个取值处的值（圆点）。翻转一个符号，会使$S_{16}$移到相邻点，距离为$\frac12$。右图：对$m \le 40$，比较$f(S_m)^2$的熵（实线）和@eq:lsi-cube给出的上界（虚线）。细实线是$0.718$和$1.135$，即对这个$f$，@eq:lsi-gauss两边的极限。
:::

::: proof
首先设$f$的各阶导数都连续，并且在某个球外等于$0$。取@thm:lsi-poincare的证明中关于$nm$个符号的和$S_m$。原来用来得到@eq:lsi-clt-step的估计现在给出
$$ \operatorname{Ent}\big( f(S_m)^2 \big) \le 2 \, \mathbb{E} \lvert \nabla f(S_m) \rvert^2 + \frac{n C'}{2\sqrt m} , $$
因为常数是$\frac12$而非$\frac14$。函数$y^2 \log y^2$连续，且在$y = 0$处的值为$0$。所以$f^2 \log f^2$、$f^2$和$\lvert \nabla f \rvert^2$有界且连续，而$m \to \infty$给出@eq:lsi-gauss。

现在设$f$如同定理中所述，并设$f_R$为该证明第2步中的函数。那里的一致逼近给出：对$f_R$，@eq:lsi-gauss成立。当$R \to \infty$时，有$\mathbb{E} f_R(g)^2 \to \mathbb{E} f(g)^2$和$\mathbb{E} \lvert \nabla f_R(g) \rvert^2 \to \mathbb{E} \lvert \nabla f(g) \rvert^2$。$f_R^2 \log f_R^2$在每一点都收敛到$f^2 \log f^2$，并且它们都不小于$-\frac1e$。由Fatou引理
$$ \mathbb{E}\big[ f(g)^2 \log f(g)^2 \big] \le \liminf_{R \to \infty} \mathbb{E}\big[ f_R(g)^2 \log f_R(g)^2 \big] , $$
所以 $\operatorname{Ent}(f(g)^2) \le \liminf \operatorname{Ent}(f_R(g)^2) \le 2 \, \mathbb{E} \lvert \nabla f(g) \rvert^2$。
:::

::: example ex:lsi-exponential (具有相等性的函数)
设$n = 1$，$f(x) = e^{ax}$，其中$a \in \mathbb{R}$。由$\mathbb{E} e^{sg} = e^{s^2/2}$及其导数$\mathbb{E}[g e^{sg}] = s e^{s^2/2}$，取$s = 2a$，得到
$$ \operatorname{Ent}(e^{2ag}) = 2a \cdot 2a e^{2a^2} - e^{2a^2} \cdot 2a^2 = 2a^2 e^{2a^2} , \qquad 2 \, \mathbb{E} f'(g)^2 = 2a^2 e^{2a^2} . $$
所以指数函数使等式成立，常数$2$就是最优的。在方差的情形，等式在线性函数处成立。
:::

对数Sobolev不等式比Poincaré不等式更强。如果一个分布满足@eq:lsi-gauss，其中用常数$2v$代替$2$，那么它满足@eq:lsi-poincare，常数为$v$（@exr:lsi-poincare-from-log）。反过来不成立：直线上的指数分布满足Poincaré不等式[@bakrygentilledoux2014，第4章]，但不满足对数Sobolev不等式（@exr:lsi-exponential-law）。在立方体上，@thm:lsi-cube还能给出平均值的$L^q$范数的界（@exr:lsi-hypercontractive）。

::: check chk:lsi-gross
1. 设$A \subseteq \{-1, 1\}^n$有$k > 0$个点。对$\mathbf{1}_A$应用@thm:lsi-cube。你能得到立方体中恰有一个端点在$A$的边有多少条？
2. @thm:lsi-gauss的证明中，哪里用到了$f$在球外等于$0$？
:::
