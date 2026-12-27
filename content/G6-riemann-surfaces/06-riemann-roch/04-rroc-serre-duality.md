---
title: 塞尔对偶与定理
---

对于$D = 0$，障碍是全纯微分。对于其他除子，障碍是零点和极点由$D$规定的微分。

## 留数配对

对于在$X$上的除子$D$，令
$$ \Omega(D) = \{ \omega : \omega \text{ is a nonzero meromorphic differential on } X \text{ with } \operatorname{div} \omega \geq D \} \cup \{ 0 \} . $$ {#eq:rroc-omega-space}
然后 $\Omega(0) = \Omega(X)$。正数 $D(p)$要求一个零，负数则允许一个极点。这与 $L(D)$的规则相反。设 $K = \operatorname{div} \omega_0$。每个亚纯微分形式都是 $f \omega_0$ 一个亚纯函数 $f$（@prop:sdf-quotient），且 $\operatorname{div}(f \omega_0) \geq D$ 表明 $\operatorname{div} f + K - D \geq 0$。因此 $f \mapsto f \omega_0$ 是一个同构 $L(K - D) \to \Omega(D)$，
$$ \dim \Omega(D) = l(K - D) . $$ {#eq:rroc-omega-dimension}

::: definition def:rroc-residue-pairing (留数配对)
对于$r \in \mathcal{R}$及在$X$上的亚纯微分形式$\omega$，设
$$ \langle r, \omega \rangle = \sum_{p \in X} \operatorname{Res}_p(r_p \, \omega) . $$ {#eq:rroc-residue-pairing}
$H^1(D)$与$\Omega(D)$之间的*留数配对*，是把$r$和$\omega \in \Omega(D)$的类映为$\langle r, \omega \rangle$的双线性映射。
:::

::: lean def:rroc-residue-pairing
:::

这个和是有限的，因为$r_p$和$\omega$在除有限多个点之外的所有点处都是全纯的。这种配对在类上是良定义的。设$\omega \in \Omega(D)$。若$r \in \mathcal{R}(D)$，则$r_p \omega$在$p$处的阶至少为$- D(p) + D(p) = 0$，因此它没有留数。若$r = f \in \mathcal{M}(X)$，则$\langle f, \omega \rangle$是亚纯微分$f \omega$的所有留数之和，由@thm:sdf-residue-theorem知其等于$0$。

有一个族会被反复使用。设$\omega \neq 0$，设$k = \operatorname{ord}_p \omega$，设$z$为以$p$为中心的坐标卡。$\omega$在$p$处的*检验族*在$p$处的芽是$z^{-k - 1}$，在别处都是$0$。由于$\omega = (a z^k + \cdots) \, dz$且$a \neq 0$，它与$\omega$的配对是$a \neq 0$。

::: example ex:rroc-pairing (亏格为2时无穷远处的配对)
在$y^2 = x^5 - 1$上使用$\infty$处的坐标卡$v$，取$x = 1/u$、$y = v/u^3$和$v^2 = u - u^6$。则$u = v^2 + O(v^{12})$，并且
$$ \frac{dx}{y} = - \frac{u \, du}{v} = - 2 v^2 \big( 1 + O(v^{10}) \big) \, dv , \qquad \frac{x \, dx}{y} = - \frac{du}{v} = - 2 \big( 1 + O(v^{10}) \big) \, dv . $$
@fig:rroc-pairing给出了对$n = 1, \dots, 5$而言在$\infty$处的芽为$v^{-n}$、在别处为$0$的这些族的配对。其中只有两个不是$0$。因此$v^{-1}$和$v^{-3}$构成$H^1(0)$的一组基。$v^{-2}$、$v^{-4}$和$v^{-5}$的类是$0$，而事实上$x$、$x^2$和$y$在$\infty$处确实具有这些主部。
:::

::: figure fig:rroc-pairing {fig=g6-rroc-pairing width=0.8}
$\operatorname{Res}_\infty(v^{-n} \omega)$的数值表在$y^2 = x^5 - 1$上，取$D = 0$。行是$\Omega(X)$的基$dx/y$、$x \, dx/y$，列是尾部$v^{-n}$。最后一行给出具有该主部的函数，如果存在的话。
:::

## 塞尔对偶

::: theorem thm:rroc-serre-duality (塞尔对偶) {lean="none: the proof needs the residue theorem on a compact surface for the residue pairing, which Mathlib does not have"}
设$D$是紧黎曼曲面$X$上的除子。留数配对给出从$\Omega(D)$到$H^1(D)$的对偶空间的同构。特别地
$$ h^1(D) = l(K - D) . $$ {#eq:rroc-serre-dimension}
:::

这就是紧黎曼曲面上除子的**塞尔对偶**。为了证明，我们把$H^1(D)$上的泛函看作线性映射$\varphi \colon \mathcal{R} \to \mathbb{C}$，它在$\mathcal{R}(D)$和$\mathcal{M}(X)$上取值为$0$。对$f \in \mathcal{M}(X)$和这样的$\varphi$，令
$$ (f \varphi)(r) = \varphi(f r) , \qquad r \in \mathcal{R} . $$
若$f \in L(A)$且$r \in \mathcal{R}(D - A)$，则$f r \in \mathcal{R}(D)$，因为$-A(p) - (D(p) - A(p)) = -D(p)$。所以$f \varphi$在$\mathcal{R}(D - A)$上和在$\mathcal{M}(X)$上都是$0$：它是$H^1(D - A)$上的泛函。对于微分的泛函$\varphi_\omega(r) = \langle r, \omega \rangle$，有$f \varphi_\omega = \varphi_{f \omega}$。

::: lemma lem:rroc-functionals (两个泛函相差一个因子) {lean="none: the proof uses the first form of the Riemann-Roch theorem, which Mathlib does not have"}
设$\varphi_1$和$\varphi_2$是$H^1(D)$上的非零泛函。存在非零$f_1, f_2 \in \mathcal{M}(X)$满足$f_1 \varphi_1 = f_2 \varphi_2$。
:::

::: proof
设 $p \in X$ 和 $A = n p$，其中 $n > \max(0, \deg D)$ 为整数。映射
$$ L(A) \times L(A) \to H^1(D - A)^* , \qquad (f_1, f_2) \mapsto f_1 \varphi_1 - f_2 \varphi_2 , $$
到$H^1(D - A)$的对偶空间中的映射是线性的。由黎曼不等式，对有效除子$A$，左边维数至少为$2(n + 1 - g)$。由于$\deg(D - A) < 0$、$l(D - A) = 0$，且@thm:rroc-first-form给出了右边的维数：
$$ h^1(D - A) = - (\deg D - n + 1 - g) = n - \deg D - 1 + g . $$
左边增长像$2n$，右边增长像$n$。当$n > 3g - 3 - \deg D$时，左边更大，因此存在$(f_1, f_2) \neq (0, 0)$使$f_1 \varphi_1 = f_2 \varphi_2$。假设$f_1 = 0$。则对每个$r \in \mathcal{R}$都有$f_2 \neq 0$和$\varphi_2(f_2 r) = 0$。每个$s \in \mathcal{R}$都形如$f_2 r$，其中$r = s/f_2$，所以$\varphi_2 = 0$，这与假设矛盾。因此$f_1 \neq 0$，同样有$f_2 \neq 0$。
:::

::: proof (@thm:rroc-serre-duality的证明)
*第1步：该映射是单射。* 设$\omega \in \Omega(D)$不为零。$\omega$与它在任意点的检验族的配对不为$0$。因此$\varphi_\omega \neq 0$。

*第2步：与一个微分的比较。* 设$\varphi \neq 0$是$H^1(D)$上的泛函。设$\omega_0$是$X$上任意非零亚纯微分，令$K_0 = \operatorname{div} \omega_0$。设$D_0$是满足$D_0(p) = \min(D(p), K_0(p))$的除子。则$D_0 \leq D$和$D_0 \leq K_0$，因此$\varphi$和$\varphi_{\omega_0}$在$\mathcal{R}(D_0)$和$\mathcal{M}(X)$上都等于$0$。由第1步，对于除子$K_0$，有$\varphi_{\omega_0} \neq 0$。由@lem:rroc-functionals对$D_0$的应用，存在非零的$f_1, f_2 \in \mathcal{M}(X)$使$f_1 \varphi = f_2 \varphi_{\omega_0}$。

*第3步：$\varphi$对应的微分。* 设$\omega = (f_2/f_1) \, \omega_0$。对$s \in \mathcal{R}$，
$$ \varphi(s) = (f_1 \varphi)(s/f_1) = (f_2 \varphi_{\omega_0})(s/f_1) = \varphi_{\omega_0}(f_2 s/f_1) = \langle s, \omega \rangle . $$ {#eq:rroc-representation}

*第4步：$\omega$的除子至少为$D$。* 假设对某个$p$有$k = \operatorname{ord}_p \omega < D(p)$。$\omega$在$p$处的检验族$s$在$p$处的阶为$-k - 1 \geq - D(p)$，所以$s \in \mathcal{R}(D)$且$\varphi(s) = 0$。但$\langle s, \omega \rangle \neq 0$，与@eq:rroc-representation矛盾。因此$\omega \in \Omega(D)$且$\varphi = \varphi_\omega$。

因此从$\Omega(D)$到$H^1(D)$的对偶空间的映射是同构。由@thm:rroc-first-form，$H^1(D)$是有限维的，所以其对偶空间有相同的维数。结合@eq:rroc-omega-dimension即得@eq:rroc-serre-dimension。
:::

第1步是较容易的一半，它给出$l(K - D) \leq h^1(D)$。另一半说明除了微分没有什么能阻碍一个函数，并且需要对大的$n$计数。

## 定理

::: theorem thm:rroc-riemann-roch (黎曼-罗赫定理) {lean="none: Mathlib has no Riemann-Roch theorem for compact Riemann surfaces"}
设$D$是紧黎曼曲面$X$上的除子，该曲面亏格为$g$，$K$是其典范除子。则
$$ l(D) - l(K - D) = \deg D + 1 - g . $$ {#eq:rroc-riemann-roch}
:::

::: proof
把@thm:rroc-serre-duality中的$h^1(D) = l(K - D)$代入@thm:rroc-first-form。
:::

这是**黎曼-罗赫定理**。左边涉及函数与微分，右边仅需$D$的次数和$X$的拓扑性质。左边两项一般都不是次数的函数，但它们的差是。换句话说，$l(K - D)$是当$D$有效时，在$D$处消失的微分空间的维数。

两个特例可以检验公式。对$D = 0$，它说明$1 - l(K) = 1 - g$，所以$l(K) = g$。对$D = K$，它说明$g - 1 = \deg K + 1 - g$，所以$\deg K = 2g - 2$。这是@thm:sdf-degree，我们早已知道。公式是对称的：若把$D$换成$K - D$，两边都改变符号。

::: example ex:rroc-check-genus-two (亏格为2时的全部项)
在$y^2 = x^5 - 1$上取$K = 2 \infty$。对@ex:rroc-degree-two的$D = Q_0 + \infty$，定理给出$l(K - D) = l(D) - 1 = 0$。所以除$0$外没有全纯微分在$Q_0$和$\infty$同时为零。事实上，只有$b = 0$时$(a + b x) \, dx/y$才在$\infty$处为零，而$dx/y$除$\infty$外没有零点。对$D = 2 \infty$得到$l(K - D) = l(0) = 1$，这正是$dx/y$本身。
:::

::: check chk:rroc-serre-duality
1. 设 $p \in X$。由第一种形式求出 $h^1(-p)$，并推出 $l(K + p) = g$。这对只有一个单极点的微分说明了什么？
2. 设 $\deg D = 2g - 2$。证明：若 $D \sim K$，则 $l(D) = g$；否则 $l(D) = g - 1$。
3. 在环面上对$D = [a] - [b]$在$a \neq b$时检验@eq:rroc-riemann-roch。
:::
