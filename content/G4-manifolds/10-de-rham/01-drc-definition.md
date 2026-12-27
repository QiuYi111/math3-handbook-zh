---
title: 德拉姆群
---

在去心平面上，角度形式$d\theta = (x \, dy - y \, dx)/(x^2 + y^2)$是闭合的。它不是恰当的，因为其沿单位圆的积分是$2\pi$，而不是$0$（@eq:stk-angle-integral）。在$\mathbb{R}^2$上，每一个闭合的$1$-形式都是恰当的（@thm:poincare-lemma-forms）。闭合形式与恰当形式之间的差距显现了原点处的孔洞。本节用一个向量空间来度量这种差距。

## 模恰当形式的闭形式

设$M$是$n$维流形。外微分$d \colon \Omega^k(M) \to \Omega^{k+1}(M)$是线性的。它的核是闭$k$-形式空间$Z^k(M)$（@def:dfm-closed），它在$k$次上的像是恰当$k$-形式空间$B^k(M)$（@def:dfm-exact）。由于$d \circ d = 0$（@thm:dfm-dd-zero），每个恰当形式都是闭的，且$B^k(M) \subseteq Z^k(M)$。我们约定$\Omega^{-1}(M) = 0$，于是$B^0(M) = 0$。

::: definition def:drc-de-rham-group (德拉姆群) {lean="none: Mathlib has no de Rham cohomology"}
$M$的$k$次 **de Rham 上同调**群是商向量空间
$$ H^k(M) = \frac{Z^k(M)}{B^k(M)} = \frac{\ker \big( d \colon \Omega^k(M) \to \Omega^{k+1}(M) \big)}{\operatorname{im} \big( d \colon \Omega^{k-1}(M) \to \Omega^k(M) \big)} . $$ {#eq:drc-de-rham-group}
闭形式$\omega$的陪集$[\omega] = \omega + B^k(M)$就是它的**上同调类**。两个闭形式上同调，当且仅当它们的类相同，也就是它们的差是恰当形式。
:::

有些书写作$H^k_{\mathrm{dR}}(M)$。这个商空间就是A2中的@def:quo-quotient-space。闭形式是恰当的，当且仅当它的类为$0$。当$k > n$时，除$0$以外没有$k$次形式，因为$\Lambda^k(T_p^*M) = 0$。所以$H^k(M) = 0$对$k > n$成立，对$k < 0$也成立。

::: example ex:drc-line (实数轴)
在$M = \mathbb{R}$上，每个$1$-形式都是$g(t) \, dt$，对它取$d$得到$1$-流形上的一个$2$-形式，它是$0$。所以每个$1$-形式都是闭的。每个也都是恰当的：$g \, dt = df$，其中$f(t) = \int_0^t g(s) \, ds$。所以$H^1(\mathbb{R}) = 0$。闭的$0$-形式是函数$f$，满足$f' = 0$，即常数。所以$H^0(\mathbb{R}) \cong \mathbb{R}$。
:::

对两条直线的无交并重复同样的论证，得到两个常数，每条直线上各一个。在$0$次，德拉姆群计算$M$的片段个数。

::: proposition prop:drc-h0 (0次) {lean="none: the statement uses de Rham cohomology, which Mathlib does not have"}
$H^0(M)$是定义在$M$上的局部常值函数空间。如果$M$有$m$个连通分量，且$m$是有限的，则$H^0(M) \cong \mathbb{R}^m$。
:::

::: proof
由于$B^0(M) = 0$，$H^0(M) = Z^0(M)$是满足$df = 0$的光滑函数空间。在坐标图中，$df = 0$说明$f$的每个偏导数为$0$。于是由中值定理，$f$在坐标图中的一个球上是常数。所以$f$是局部常值的。反过来，每个局部常值函数都光滑，且满足$df = 0$。局部常值函数在每个连通集上是常数。$M$的连通分支是开集，因为$M$是局部连通的。所以把$f$映到它在$m$个分支上取值的映射，是到$\mathbb{R}^m$的同构。
:::

@exr:drc-lean在Lean中证明了对$\mathbb{R}$的任一开连通集的主要步骤。

## 类的乘积

微分形式的楔积可传递到上同调类上。设$\omega$是闭$k$-形式，$\eta$是闭$l$-形式。则$d(\omega \wedge \eta) = d\omega \wedge \eta + (-1)^k \omega \wedge d\eta = 0$。若$\eta = d\sigma$是恰当的，则$\omega \wedge \eta = (-1)^k d(\omega \wedge \sigma)$是恰当的，交换$\omega$和$\eta$也成立。所以
$$ [\omega] \wedge [\eta] = [\omega \wedge \eta] $$ {#eq:drc-wedge}
这是良定义的。直和$H^*(M) = \bigoplus_{k=0}^n H^k(M)$在这个乘法下构成环，并且$[\eta] \wedge [\omega] = (-1)^{kl} [\omega] \wedge [\eta]$。在环面$T^2$上（角为$\theta$和$\varphi$），有$[d\theta] \wedge [d\varphi] = [d\theta \wedge d\varphi]$，而@sec:drc-spheres-tori表明这个类不是$0$。

## 诱导映射

设$F \colon M \to N$是光滑映射。拉回与$d$可交换（@thm:dfm-pullback-d）。所以$F^*$把闭形式映为闭形式，把恰当形式映为恰当形式：$F^*(d\eta) = d(F^*\eta)$。

::: definition def:drc-induced-map (诱导映射) {lean="none: the definition uses de Rham cohomology, which Mathlib does not have"}
光滑映射$F \colon M \to N$在$k$次上的 **诱导映射** 是线性映射
$$ F^* \colon H^k(N) \to H^k(M), \qquad F^*[\omega] = [F^*\omega] . $$ {#eq:drc-induced-map}
:::

由于$(G \circ F)^* = F^* \circ G^*$对形式成立，对类也成立，且$\mathrm{id}^* = \mathrm{id}$。若$F$是微分同胚，则$F^*$有逆$(F^{-1})^*$。所以微分同胚的流形在各次上的德拉姆群都同构。诱导映射也保持乘积@eq:drc-wedge，因为$F^*(\omega \wedge \eta) = F^*\omega \wedge F^*\eta$。

## 圆

第八章找出了圆上的所有闭形式。在$S^1$上，每个$1$-形式$\eta$都是$c \, d\theta + df$，其中$c = \frac{1}{2\pi} \int_{S^1} \eta$（@prop:dfm-angle-form）。用本节的语言说，这是我们计算的第一个正次的德拉姆群。

::: proposition prop:drc-circle (圆) {lean="none: the statement uses de Rham cohomology, which Mathlib does not have"}
积分给出同构
$$ H^1(S^1) \to \mathbb{R}, \qquad [\eta] \mapsto \int_{S^1} \eta , $$ {#eq:drc-circle}
且$H^1(S^1)$由$[d\theta]$张成。又$H^0(S^1) \cong \mathbb{R}$，对$k \ge 2$有$H^k(S^1) = 0$。
:::

::: proof
在$S^1$上，每个$1$-形式都是闭的。恰当形式$df$在$S^1$上的积分为$0$（@prop:stk-exact-zero），所以映射@eq:drc-circle是良定义的。它是线性的；由于$\int_{S^1} d\theta = 2\pi$，它是满射。若$\int_{S^1} \eta = 0$，则$c = 0$在@eq:dfm-circle-forms中，且$\eta = df$是恰当的。所以该映射是单射。其他次数由@prop:drc-h0和$\dim S^1 = 1$得出。
:::

证明分两部分，一般理论会重复这两部分。斯托克斯定理表明，积分非零的闭形式不是恰当的。构造表明，积分为$0$的闭形式是恰当的。这里的构造是沿圆的原函数；一般情形下是@sec:drc-homotopy中的同伦算子和@sec:drc-mayer-vietoris中的迈耶-维托里斯序列。

::: check chk:drc-definition
1. 求$\mathbb{R}$与$S^1$的不相交并的$H^0$和$H^1$。
2. 设$\omega = d\theta$和$\eta = d\theta + d(\cos\theta)$在$S^1$上。$\omega$和$\eta$是否同上同调？$[\omega] \wedge [\eta]$是什么？
3. 设$F \colon S^1 \to S^1$把角$F(\theta) = 3\theta$作用。求$F^*[d\theta]$，写成$[d\theta]$的倍数。
:::
