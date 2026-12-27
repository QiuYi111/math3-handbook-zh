---
title: 模性定理与费马大定理
---

第12.4节把一条曲线与一个尖点形式对应起来。本节说明每条曲线都有对应的形式，然后介绍建立在这一定理之上的费马大定理的证明。

## 模性定理

群$\Gamma_0(N)$作用在$\mathbb{H}$上，商$\Gamma_0(N)\backslash\mathbb{H}$补上尖点后，是一个紧黎曼面。它就是定义在$\mathbb{Q}$上的模曲线$X_0(N)$，其亏格为$\dim S_2(\Gamma_0(N))$。所以$X_0(11)$的亏格为 1，它是与 11a3 同源的椭圆曲线 [@cremona1997]。

::: theorem thm:bsdm-modularity (模性定理)
设$E$是定义在$\mathbb{Q}$上、导子为$N$的椭圆曲线。在$S_2(\Gamma_0(N))$中存在一个新形式$f = \sum b_n q^n$，对每个$n \ge 1$都有$b_n = a_n$。因此$L(E, s) = L(f, s)$，并且存在一个定义在$\mathbb{Q}$上的非常值映射，从$X_0(N)$满射到$E$。
:::

我们陈述**模性定理**，但不给出证明。谷山在1955年提出了这一问题的一种形式，志村使它变得精确。韦伊在1967年证明，$L(E, s)$及其扭曲的函数方程蕴含模性，且以导子作为级 [@weil1967]。

威尔斯于1995年证明了半稳定曲线的情形 [@wiles1995]，其中一步由威尔斯与泰勒共同完成 [@taylorwiles1995]。布雷尤尔、康拉德、戴蒙德和泰勒于2001年将证明推广到所有定义在$\mathbb{Q}$上的曲线 [@breuil2001]。根据第12.4节，该定理蕴含@thm:bsdm-continuation。

## 费尔曲线

由@prop:dio-flt4和@def:dio-flt后的注记，费马大定理归结为指数 4 和奇素数。欧拉处理了$p = 3$的情形 [@euler1770]，其中有一个可补上的缺口，T1 对此有说明。所以设$p \ge 5$为素数，并假设
$$ a^p + b^p = c^p $$ {#eq:bsdm-fermat}
其中$a$、$b$、$c$是非零整数。我们可以约去公因数，并假设$\gcd(a, b, c) = 1$。若一个素数整除其中两个数，它也整除第三个数，所以它们两两互素。其中恰好一个是偶数，因为两个奇数之和是偶数。

由于$p$是奇数，@eq:bsdm-fermat写成$a^p + b^p + (-c)^p = 0$，它关于$a$、$b$、$-c$对称，且三者同时变号时不变。通过置换，我们可以取$b$为偶数。必要时全部变号，可以取$a \equiv 3 \pmod 4$。令
$$ A = a^p , \qquad B = b^p , \qquad C = c^p , \qquad A + B = C . $$
对奇数$a$，有$a^2 \equiv 1 \pmod 8$，所以$A = a^p \equiv a \equiv 3 \pmod 4$。又有$2^5 \mid B$，因为$b$是偶数，且$p \ge 5$。我们称这些为归一化解。

Frey 提出，一个解会给出具有奇特性质的椭圆曲线 [@frey1986]。该解的**弗雷曲线**是
$$ E_{A, B} : \ y^2 = x(x - A)(x + B) = x^3 + (B - A)x^2 - ABx . $$ {#eq:bsdm-frey}
它的根$0$、$A$、$-B$两两之差为$A$、$B$、$C$（@fig:bsdm-frey），都是$p$次幂，所以判别式几乎是一个$2p$次幂。

::: figure fig:bsdm-frey {fig=t4-bsdm-frey width=0.85}
三次式$x(x - A)(x + B)$，取示例值$A = 3$、$B = 5$，其根$-B$、$0$、$A$在$x$轴上。三个根之间的间距为$B$、$A$、$A + B = C$。对$a^p + b^p = c^p$的一个解，每个间距都是一个$p$次幂。
:::

::: proposition prop:bsdm-frey-discriminant (弗雷曲线)
设$(a, b, c)$是@eq:bsdm-fermat的归一化解，其中$p \ge 5$，并设$E_{A, B}$是它的弗雷曲线。

（a）方程@eq:bsdm-frey满足$\Delta = 16(ABC)^2 = 16(abc)^{2p}$和$c_4 = 16(A^2 + AB + B^2)$。

（b）设$q$为奇素数。若$q \nmid abc$，则$E_{A, B}$在$q$处有好约化。若$q \mid abc$，则@eq:bsdm-frey在$q$处极小，且$E_{A, B}$在那里有乘法约化。

（c）$E_{A, B}$在 2 处有乘法约化。所以它是半稳定的，其导子是整除$abc$的所有素数的乘积。
:::

::: proof
（a）对$y^2 = (x - e_1)(x - e_2)(x - e_3)$，由@sec:glaw-weierstrass得判别式为$16\prod_{i < j}(e_i - e_j)^2$。利用差值$A$、$B$、$C$，这给出$16(ABC)^2$。系数为$a_2 = B - A$和$a_4 = -AB$，所以$b_2 = 4(B - A)$，$b_4 = -2AB$，且
$$ c_4 = b_2^2 - 24b_4 = 16(B - A)^2 + 48AB = 16(A^2 + AB + B^2) . $$

（b）若$q \nmid abc$，则$q \nmid \Delta$，约化是好约化。令$q \mid abc$。由于$a$、$b$、$c$两两互素，$q$恰好整除$A$、$B$、$C$中的一个。若$q \mid A$，则$A^2 + AB + B^2 \equiv B^2 \not\equiv 0$。若$q \mid B$，则是$\equiv A^2 \not\equiv 0$。若$q \mid C$，则$B \equiv -A$，并且是$\equiv A^2 - A^2 + A^2 = A^2 \not\equiv 0$。所以$q \nmid c_4$。取$u = q$作变量替换，会把$c_4$除以$q^4$，所以方程在$q$处极小。由于$q \mid \Delta$且$q \nmid c_4$，约化是乘法约化。

（c）在 2 处需要变量替换，@exr:bsdm-frey-two做了这件事。假设 (c) 成立，坏约化的每个素数都整除$\Delta$，从而整除$abc$，且每个都满足$f_q = 1$。
:::

所以$E_{A, B}$的导子很小，判别式接近一个$2p$次幂。这种矛盾推动了证明。

## Ribet 定理

$\overline{\mathbb{Q}}/\mathbb{Q}$的伽罗瓦群通过@prop:isog-galois-gl2的表示模$p$的约化$\mathrm{GL}_2(\mathbb{Z}/p\mathbb{Z})$，作用在$p$-挠点$E[p] \cong (\mathbb{Z}/p\mathbb{Z})^2$上。对模曲线，这个作用来自它的新形式。Serre 猜想，它来自一个形式，而该形式的级可由这个作用本身读出 [@serre1987]。对弗雷曲线，每个奇数$q \mid abc$都满足$v_q(\Delta) = 2p\,v_q(abc)$，它是$p$的倍数。于是作用在$E[p]$上看不到$q$，所以$q$应从级中消失 [@serre1987]。在 2 处，极小判别式的赋值为$2p\,v_2(b) - 8$，它不被$p$整除，所以 2 保留。Ribet 证明了费马定理所需的这一情形 [@ribet1990]。

::: theorem thm:bsdm-ribet (兰兰)
设$p \ge 5$为素数，设$E_{A, B}$是@eq:bsdm-fermat的归一化解的弗雷曲线。若$E_{A, B}$是模的，则$S_2(\Gamma_0(2))$包含一个非零的尖点形式。
:::

我们不给出证明。证明需要作用在$E[p]$上是不可约的，对于弗雷曲线，这由马祖关于同源的工作得出[@mazur1977]，正如里贝特所解释的[@ribet1990]。

## 费马大定理

::: theorem thm:bsdm-flt (费马大定理)
对于每一个整数$n \ge 3$，方程$x^n + y^n = z^n$在正整数范围内无解。
:::

::: proof
每个$n \ge 3$都能被4或某个奇素数$p$整除，而对$n$的一个解可以推出对该因子的一个解，如同T1所示。指数4的情形是@prop:dio-flt4，$p = 3$是欧拉的情形[@euler1770]。设$p \ge 5$，并假设$x^p + y^p = z^p$有正整数解。那么上述步骤给出一个规范化解$(a, b, c)$及其弗雷曲线$E_{A, B}$。由@prop:bsdm-frey-discriminant可知它是半稳定的。由@thm:bsdm-modularity可知，在威尔斯与泰勒-威尔斯的半稳定情形下，它是模的。由@thm:bsdm-ribet可知，在$S_2(\Gamma_0(2))$中存在一个非零形式。这与@eq:bsdm-small-levels矛盾。因此不存在解。
:::

证明引用了$p = 3$、@thm:bsdm-modularity、@thm:bsdm-ribet和@eq:bsdm-small-levels的情形。它把@prop:bsdm-frey-discriminant的第（c）部分以及归约步骤留给@exr:bsdm-frey-two和@exr:bsdm-deduce-flt。@fig:bsdm-proof-map画出了这条推导链。

::: figure fig:bsdm-proof-map {fig=t4-bsdm-proof-map width=0.95}
$p \ge 5$情形下费马大定理的证明，由五个方框组成一条链。方程$a^p + b^p = c^p$的一个解给出弗雷曲线，它是半稳定的，判别式为$16(abc)^{2p}$。威尔斯与泰勒-威尔斯使它成为水平为$N = \prod_{q \mid abc} q$的模曲线。里贝特在塞雷之后把水平降到2。空间$S_2(\Gamma_0(2))$为0，矛盾。
:::

::: check chk:bsdm-fermat
1. 对于@fig:bsdm-frey中的示例值$A = 3$、$B = 5$，计算@eq:bsdm-frey的$\Delta$和$c_4$。
2. 为何对满足$\gcd(a, b, c) = 1$的解，恒有$2 \mid abc$成立？
3. 如果$S_2(\Gamma_0(2))$不为零，证明会需要什么？
:::
