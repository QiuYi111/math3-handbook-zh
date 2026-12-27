---
title: 基本群与 H₁
---

环路是端点相等的映射$I \to X$，而奇异$1$-单形是映射$\Delta^1 \to X$。因此每条环路都是一个$1$-闭链。本节表明，这条闭链的类只取决于环路的路径类，并且由此得到从$\pi_1$到$H_1$的映射就是交换化。因此，每个路径连通空间的$H_1$都可由其基本群得出。

## 路径作为链

我们如@sec:shom-singular中那样把$\Delta^1$与$I$等同，从而每条路径$f$都是满足$\partial f = f(1) - f(0)$的奇异$1$-单形。如第二章所述，我们用$c_x$表示$x$处的常值路径，用$f \cdot g$表示路径的乘积，用$\bar{f}$表示反向路径。当两条$1$-链相差一个边界时，我们记作$a \sim b$。

::: lemma lem:shom-paths (相差边界的路径) {lean="none: this library has not stated it yet"}
设$f$和$g$是$X$中的路径。

1. 每条常值路径$c_x$都是一个边界。
2. 如果 $f \simeq_p g$，那么 $f \sim g$。
3. 如果 $f(1) = g(0)$，那么 $f \cdot g \sim f + g$。
4. $\bar{f} \sim -f$.
:::

::: proof
对于第1部分，取值为$x$的常值奇异$2$-单形$\kappa$满足$\partial \kappa = c_x - c_x + c_x = c_x$。

第二部分中，设$F \colon I \times I \to X$是从$f$到$g$的路径同伦。因此有$F(s, 0) = f(s)$、$F(s, 1) = g(s)$、$F(0, t) = x$和$F(1, t) = y$。将正方形沿对角线剪成两个三角形$[(0, 0), (1, 0), (1, 1)]$和$[(0, 0), (0, 1), (1, 1)]$，并将这些仿射映射与$F$复合。这得到奇异$2$-单纯形$\tau_1$和$\tau_2$。设$d$为$F$在对角线上的值。则
$$ \partial \tau_1 = c_y - d + f , \qquad \partial \tau_2 = g - d + c_x . $$
因此$f - g = \partial (\tau_1 - \tau_2) + c_x - c_y$，由第1部分可知它是一个边界。

第3部分中，定义$\tau \colon \Delta^2 \to X$为$\tau(t_0, t_1, t_2) = (f \cdot g)(\tfrac12 t_1 + t_2)$。边$\tau \circ \delta_2$是$s \mapsto (f \cdot g)(\tfrac12 s) = f(s)$。边$\tau \circ \delta_0$是$s \mapsto (f \cdot g)(\tfrac12 + \tfrac12 s) = g(s)$。边$\tau \circ \delta_1$是$f \cdot g$（@fig:shom-hurewicz）。所以$\partial \tau = g - f \cdot g + f$。

第4部分中，第3部分给出$f \cdot \bar{f} \sim f + \bar{f}$。由@prop:fgrp-path-laws、$f \cdot \bar{f} \simeq_p c_x$和$c_x \sim 0$（第1、第2部分）得$f + \bar{f} \sim 0$。
:::

::: figure fig:shom-hurewicz {fig=g5-shom-hurewicz width=0.8}
第3部分中@lem:shom-paths的奇异$2$-单形$\tau$。左图是三角形$\Delta^2$，以及其上$\tau$取常值的直线。每条这样的直线都平行于从$e_1$到其对边中点的线段。右图是它的像：三条边分别为$f$、$g$和$f \cdot g$，因此$\partial \tau = g - f \cdot g + f$。
:::

第3部分的映射$\tau$是$f \cdot g$与三角形投影到其边$[e_0, e_2]$的复合，该投影把$e_1$映到中点。因此$\tau$填满了由$f$$g$$f \cdot g$围成的三角形，并不带来新信息。它的意义就在于它确实存在。

## 胡尔维茨定理

::: definition def:shom-hurewicz (胡尔维茨同态) {lean="none: Mathlib has no Hurewicz homomorphism"}
设$x_0 \in X$。**胡尔维茨同态**是映射$h \colon \pi_1(X, x_0) \to H_1(X)$：$h[f] = [f]$，它把环路的路径类映为该环路作为$1$-闭链的同调类。
:::

该映射由@lem:shom-paths的第2部分知是良定义的，由第3部分知是同态：$h([f][g]) = [f \cdot g] = [f] + [g]$。群$H_1(X)$是阿贝尔群。因此由@prop:hom-abelianization，$h$可经阿贝尔化$\pi_1(X, x_0)^{\mathrm{ab}} = \pi_1(X, x_0) / [\pi_1, \pi_1]$分解。

::: theorem thm:shom-hurewicz (胡尔维茨) {lean="none: Mathlib has no theorem of Hurewicz"}
设$X$是路径连通的且$x_0 \in X$。则$h \colon \pi_1(X, x_0) \to H_1(X)$是满射，其核是交换子群。因此$h$诱导了一个同构。
$$ \pi_1(X, x_0)^{\mathrm{ab}} \cong H_1(X) . $$
:::

::: proof
对每个点$x$，选取一条从$x_0$到$x$的路径$\gamma_x$，满足$\gamma_{x_0} = c_{x_0}$。把$x \mapsto \gamma_x$按线性性延拓为同态$\Gamma \colon C_0(X) \to C_1(X)$。对于从$x$到$y$的路径$\sigma$，令
$$ \langle \sigma \rangle = \gamma_x \cdot \sigma \cdot \bar{\gamma}_y , $$
$x_0$处的环路。由@lem:shom-paths的第3、第4部分，$h[\langle \sigma \rangle] = [\sigma + \gamma_x - \gamma_y] = [\sigma - \Gamma(\partial \sigma)]$。

映射$h$是满射。设$z = \sum_k m_k \sigma_k$是一个$1$-闭链。则
$$ h \Big( \prod_k [\langle \sigma_k \rangle]^{m_k} \Big) = \Big[ \sum_k m_k \sigma_k - \Gamma \Big( \partial \sum_k m_k \sigma_k \Big) \Big] = [z - \Gamma(\partial z)] = [z] , $$
因为 $\partial z = 0$。

核包含在交换子群中。设$A = \pi_1(X, x_0)^{\mathrm{ab}}$，以加法表示；设$q \colon \pi_1(X, x_0) \to A$为商映射。在基上由$\Phi(\sigma) = q[\langle \sigma \rangle]$定义一个同态$\Phi \colon C_1(X) \to A$。设$\tau$为一个奇异$2$-单形，其顶点为$x = \tau(e_0)$、$y = \tau(e_1)$和$z = \tau(e_2)$，三条边为$\sigma_0 = \tau \circ \delta_0$、$\sigma_1 = \tau \circ \delta_1$和$\sigma_2 = \tau \circ \delta_2$。则
$$ \langle \sigma_2 \rangle \cdot \langle \sigma_0 \rangle \cdot \overline{\langle \sigma_1 \rangle} \simeq_p \gamma_x \cdot (\sigma_2 \cdot \sigma_0 \cdot \bar{\sigma}_1) \cdot \bar{\gamma}_x $$
由@prop:fgrp-path-laws，因为路径$\bar{\gamma}_y \cdot \gamma_y$和$\bar{\gamma}_z \cdot \gamma_z$相消。环路$\sigma_2 \cdot \sigma_0 \cdot \bar{\sigma}_1$是$\tau$作用于$\Delta^2$中绕其边界的环路之所得。由@prop:htpy-convex，该环路与常值环路路径同伦，因为$\Delta^2$是凸的。因此$\Phi(\sigma_2) + \Phi(\sigma_0) - \Phi(\sigma_1) = 0$，即$\Phi(\partial \tau) = 0$。因此$\Phi$在$B_1(X)$上为零。

现在设$f$是$x_0$处的环路，且$h[f] = 0$。则闭链$f$是一个边界，因此$\Phi(f) = 0$。但$\langle f \rangle = c_{x_0} \cdot f \cdot c_{x_0} \simeq_p f$，所以$\Phi(f) = q[f]$。于是$q[f] = 0$，且$[f]$属于交换子群。

因为$H_1(X)$是阿贝尔群，所以交换子群包含在核中。于是核就是交换子群，且由@prop:hom-abelianization，$h$诱导出同构$A \cong H_1(X)$。其逆映射是$\Phi$在$H_1(X)$上诱导的映射。
:::

如果$X$不是路径连通的，@lem:shom-components把$H_1(X)$表示为各路径连通分支的$H_1$的直和，且该定理对每个路径连通分支都适用。

## 贯穿本书的示例空间

对每个其群已求出的空间，胡尔维茨定理给出它的$H_1$。与@thm:shom-h0一起，它给出前两个同调群。

::: corollary cor:shom-h1-examples (贯穿本书的示例空间的第一同调) {lean="none: the proof needs the theorem of Hurewicz, which Mathlib does not have"}
下列空间具有所示的第一同调群。

1. 圆周：$H_1(S^1) \cong \mathbb{Z}$；对$n \ge 2$，球面$S^n$：$H_1(S^n) = 0$。
2. $k$个圆周的楔和：$\mathbb{Z}^k$。
3. 环面$T^2$：$\mathbb{Z}^2$；曲面$M_g$：$\mathbb{Z}^{2g}$。
4. 射影平面$\mathbb{R}P^2$：$\mathbb{Z}/2$；曲面$N_h$：$\mathbb{Z}^{h-1} \oplus \mathbb{Z}/2$；因此克莱因瓶$K = N_2$有$\mathbb{Z} \oplus \mathbb{Z}/2$。
5. 射影空间 $\mathbb{R}P^n$对于 $n \ge 2$：$\mathbb{Z}/2$，以及透镜空间 $L(m, r)$：$\mathbb{Z}/m$。
:::

::: proof
每个空间都是路径连通的。第1部分由@thm:fgrp-circle和@prop:fgrp-sphere得出。对于第2部分，@prop:svk-wedge给出$k$个字母上的自由群，其交换化是$\mathbb{Z}^k$。第3、4部分是@cor:svk-abelianization-distinguishes，它计算了@prop:svk-surfaces中各群的交换化。由@prop:cw-klein-rp2知，克莱因瓶是$N_2$。对于第5部分，@cor:covr-rpn和@prop:covr-lens的群$\mathbb{Z}/2$和$\mathbb{Z}/m$是阿贝尔群。
:::

这些群与@prop:shom-torus、@prop:shom-rp2、@prop:shom-klein的单纯同调群$H^\Delta_1$一致。这是@sec:shom-comparison中给出的比较的第一个实例。胡尔维茨定理不涉及$H_2$。对于环面，@prop:shom-torus在Δ复形中找到了一个$2$-闭链，而@sec:shom-comparison指出它给出$H_2(T^2) \cong \mathbb{Z}$。

对于圆周，该同构把绕行一圈的环路$\omega_1$送到$H_1(S^1)$的一个生成元。映射$f \colon S^1 \to S^1$在$H_1(S^1) \cong \mathbb{Z}$上的作用方式是乘以一个整数，即$f$的度。由$h$的自然性（这从其定义即可看出），对保持基点不动的映射$f$，这个整数就是$\pi_1(S^1)$中满足$f_*[\omega_1] = [\omega_n]$的$n$。第7章以同样的方式，由$H_n(S^n) \cong \mathbb{Z}$定义映射$S^n \to S^n$的度。

该定理也说明了同调所丢失的内容。八字形图形的基本群是秩为$2$的自由群，它不是阿贝尔群，而$H_1$仅保留了$\mathbb{Z}^2$。一个基本群等于其交换子子群的空间具有$H_1 = 0$。庞加莱于1904年构造了一个闭合的$3$维流形，具有这一性质。它的群有$120$个元素，其同调群与$S^3$相同。

::: check chk:shom-hurewicz
1. 使用@lem:shom-paths证明对于具有相同端点的路径$f$、$g$、$k$，有$(f \cdot g) \cdot k \sim f + g + k$。
2. 设$a$和$b$为八字形的两个环路。求$h(a b a^{-1} b^{-1})$和$h(a^2 b^{-1})$。
3. @cor:shom-h1-examples中的哪个空间具有$H_1 \cong \mathbb{Z}/7$？
:::
