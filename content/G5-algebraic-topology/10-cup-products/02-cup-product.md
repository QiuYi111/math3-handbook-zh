---
title: 杯积
---

全文中，$R$是一个有$1$的交换环，例如$\mathbb{Z}$、$\mathbb{Z}/2$或域。取值于$R$的上链是$R$作为阿贝尔群的@def:coh-cohomology中的上链。

## 前面与后面

设$\sigma \colon \Delta^n \to X$为奇异单形，记$v_i$为$\Delta^n$的顶点$e_i$。对指标$0 \le i_0 < \cdots < i_k \le n$，令
$$ \sigma | [v_{i_0}, \ldots, v_{i_k}] = \sigma \circ [e_{i_0}, \ldots, e_{i_k}] , $$
为奇异$k$-单形，其中仿射映射$[e_{i_0}, \ldots, e_{i_k}] \colon \Delta^k \to \Delta^n$见第6.3节。当$n = p + q$时，$\sigma$的前$p$-面是$\sigma | [v_0, \ldots, v_p]$，后$q$-面是$\sigma | [v_p, \ldots, v_{p+q}]$。它们共享顶点$v_p$（@fig:cup-front-back）。

::: definition def:cup-cup (杯积（乘积）) {lean="none: the definition uses singular cochains, which Mathlib does not have"}
设$\varphi \in C^p(X; R)$和$\psi \in C^q(X; R)$。**杯积** $\varphi \smile \psi \in C^{p+q}(X; R)$ 是满足下式的上链：
$$ (\varphi \smile \psi)(\sigma) = \varphi(\sigma | [v_0, \ldots, v_p]) \, \psi(\sigma | [v_p, \ldots, v_{p+q}]) $$ {#eq:cup-cup}
对每个奇异$(p+q)$-单形$\sigma$，乘积在$R$中取。对于Delta复形$X$，同一公式定义了单纯上链的杯积。其中$x \in X_{p+q}$的前面是$d_{p+1} \cdots d_{p+q} x$，后面是$d_0^{\, p} x$，即面映射$d_0$作用$p$次。
:::

::: figure fig:cup-front-back {fig=g5-cup-front-back width=0.85}
两个$1$-上链在顶点为$v_0$、$v_1$、$v_2$的$2$-单形$\sigma$上的杯积。前面$[v_0, v_1]$送入$\alpha$，后面$[v_1, v_2]$送入$\beta$，且$(\alpha \smile \beta)(\sigma) = \alpha([v_0, v_1]) \, \beta([v_1, v_2])$。第三条边$[v_0, v_2]$不被使用。
:::

当$p = q = 0$时，公式是函数在各点上的逐点乘积。$0$-上链$1$在每个点取值为$1$，是单位元：$(1 \smile \varphi)(\sigma) = 1 \cdot \varphi(\sigma)$，也有$\varphi \smile 1 = \varphi$。该乘积在$R$上是双线性的。它在余链上满足结合律，因为$((\varphi \smile \psi) \smile \omega)(\sigma)$和$(\varphi \smile (\psi \smile \omega))(\sigma)$都等于
$$ \varphi(\sigma | [v_0, \ldots, v_p]) \, \psi(\sigma | [v_p, \ldots, v_{p+q}]) \, \omega(\sigma | [v_{p+q}, \ldots, v_{p+q+s}]) . $$
在余链上不满足交换律：对于$1$-余链，$\varphi \smile \psi$在第一条边上的值为$\varphi$，在第二条边上的值为$\psi$，而$\psi \smile \varphi$则以相反顺序给出这两个值。

## 莱布尼茨公式

@eq:coh-coboundary的余边界是$\delta \varphi = \varphi \circ \partial$，所以$(\delta \varphi)(\sigma) = \sum_i (-1)^i \varphi(\sigma | [v_0, \ldots, \hat{v}_i, \ldots, v_{n}])$，其中帽子表示省略了$v_i$。

::: proposition prop:cup-leibniz (莱布尼茨公式) {lean="none: the statement uses singular cochains, which Mathlib does not have"}
对于$\varphi \in C^p(X; R)$和$\psi \in C^q(X; R)$，
$$ \delta (\varphi \smile \psi) = \delta \varphi \smile \psi + (-1)^p \, \varphi \smile \delta \psi . $$ {#eq:cup-leibniz}
同样的结论也适用于Δ复形上的单纯上链。
:::

::: proof
设$\sigma$为维数为$p + q + 1$的奇异单纯形。由@eq:cup-cup，
$$ (\delta \varphi \smile \psi)(\sigma) = \sum_{i=0}^{p+1} (-1)^i \varphi(\sigma | [v_0, \ldots, \hat{v}_i, \ldots, v_{p+1}]) \, \psi(\sigma | [v_{p+1}, \ldots, v_{p+q+1}]) , $$
$$ (-1)^p (\varphi \smile \delta \psi)(\sigma) = \sum_{i=p}^{p+q+1} (-1)^i \varphi(\sigma | [v_0, \ldots, v_p]) \, \psi(\sigma | [v_p, \ldots, \hat{v}_i, \ldots, v_{p+q+1}]) . $$
在第二行中，符号$(-1)^p (-1)^{i-p}$等于$(-1)^i$。第一个和式中的项$i = p + 1$与第二个和式中的项$i = p$都是$\pm \varphi(\sigma | [v_0, \ldots, v_p]) \, \psi(\sigma | [v_{p+1}, \ldots, v_{p+q+1}])$，但符号相反，因此相互抵消。第一个和式中满足$i \le p$的项略去了前面一个面中的顶点。第二个和式中满足$i \ge p + 1$的项略去了后面一个面中的顶点。合起来就是$\sum_{i=0}^{p+q+1} (-1)^i (\varphi \smile \psi)(\sigma | [v_0, \ldots, \hat{v}_i, \ldots, v_{p+q+1}])$，它等于$\delta(\varphi \smile \psi)(\sigma)$。Δ复形的证明是相同的计算，只是把面映射换成$d_i$。
:::

如果$\varphi$和$\psi$是上闭链，@eq:cup-leibniz给出$\delta(\varphi \smile \psi) = 0$，因此两个上闭链的乘积仍是上闭链。如果$\varphi$是上闭链且$\psi = \delta \eta$，则$\varphi \smile \delta \eta = \pm \delta(\varphi \smile \eta)$是上边缘。同样地，对于上闭链$\psi$，$\delta \eta \smile \psi = \delta(\eta \smile \psi)$成立。因此，$\varphi \smile \psi$的上同调类只取决于$\varphi$和$\psi$的上同调类，且
$$ [\varphi] \smile [\psi] = [\varphi \smile \psi] $$
是一个良定义的乘积 $H^p(X; R) \times H^q(X; R) \to H^{p+q}(X; R)$。

## 上同调环

一个带次数的环是一个环$A = \bigoplus_{n \ge 0} A^n$，它是阿贝尔群的直和，具有$A^p A^q \subseteq A^{p+q}$。$A^n$的元素是次数为$n$的齐次元，我们记作$|a| = n$。

::: definition def:cup-ring (上同调环) {lean="none: the definition uses singular cohomology, which Mathlib does not have"}
系数在$R$中、空间为$X$的**上同调环**是分次环
$$ H^*(X; R) = \bigoplus_{n \ge 0} H^n(X; R) , $$
其中的乘积由上积通过双线性性延拓得到。带单位的分次环$A$若满足$a b = (-1)^{p q} \, b a$对所有$a \in A^p$和$b \in A^q$成立，则称为**分次交换环**。
:::

对于空间对$(X, A)$，相对环$H^*(X, A; R)$以同样的方式构造。分次环的同态保持次数、加法、乘法和单位。系数在$\mathbb{Z}$中时，我们写作$H^*(X) = H^*(X; \mathbb{Z})$。向量空间（@def:wedge-exterior-algebra）的外代数$\Lambda V$是分次交换的，这由@prop:wedge-product-rules的第2部分得到。若$x$的次数为偶数，多项式环$R[x]$是分次交换的；无论$x$的次数如何，$\mathbb{Z}/2[x]$都是分次交换的。

::: theorem thm:cup-properties (上积的性质) {lean="none: the statement uses singular cohomology, which Mathlib does not have"}
设$R$是一个具有$1$的交换环。

1. *环。* $H^*(X; R)$是结合环，以上闭链$1$的类为单位元，且乘积在$R$上是双线性的。
2. *自然性。* 映射$f \colon X \to Y$给出分次环同态$f^* \colon H^*(Y; R) \to H^*(X; R)$，因此$f^*(a \smile b) = f^* a \smile f^* b$。同伦的映射给出相同的同态，同伦等价给出环的同构。
3. *Δ复形。* 对于Δ复形$X$，同构$\theta^* \colon H^*(|X|; R) \to H^*_\Delta(X; R)$保持@prop:coh-cellular中的上积。
4. *系数。* 环同态$R \to S$——例如$\mathbb{Z} \to \mathbb{Z}/2$——给出分次环同态$H^*(X; R) \to H^*(X; S)$。
:::

::: proof
1. 上述余链恒等式对上闭链成立，并传递到上同调类。
2. 对于$X$的奇异单纯形$\sigma$，$(f \circ \sigma) | [v_0, \ldots, v_p] = f \circ (\sigma | [v_0, \ldots, v_p])$，后面一个面也成立。因此在余链上$f^\sharp(\varphi \smile \psi) = f^\sharp \varphi \smile f^\sharp \psi$，且$f^\sharp 1 = 1$。@thm:coh-cohomology-axioms的第1部分给出：对同伦的映射，$f^* = g^*$。如果$g$是$f$的同伦逆，则$f^* g^*$和$g^* f^*$都是恒等映射。
3. 映射$\theta$把单纯形$x \in X_n$送到其特征映射$\sigma_x$。前面面的包含映射$[e_0, \ldots, e_p]$是$\delta_n \circ \cdots \circ \delta_{p+1}$，且$\sigma_x \circ \delta_i = \sigma_{d_i x}$（@def:shom-delta-complex）。因此，$\sigma_x$的前面一个$p$维面是$\sigma_y$，其中$y = d_{p+1} \cdots d_n x$。同样地，后面一个面是$\sigma_{d_0^{\, p} x}$。因此$\theta^\sharp(\varphi \smile \psi) = \theta^\sharp \varphi \smile \theta^\sharp \psi$。
4. 将余上链的值与同态组合时，与$\delta$可交换，且与@eq:cup-cup中的乘积可交换。
:::

由第2部分可知，若两个空间的上同调环不同构，则它们不同伦等价。第3部分把@eq:cup-cup变成有限Δ复形上的有限表格。

## 分次交换性

上同调类的乘积在相差一个符号的意义下可交换。证明是把每个单纯形倒过来读。对于奇异$n$维单纯形$\sigma$，令$\bar{\sigma} = \sigma | [v_n, v_{n-1}, \ldots, v_0]$，即顶点顺序相反的单纯形，并令
$$ \varepsilon_n = (-1)^{n(n+1)/2} , \qquad \kappa(\sigma) = \varepsilon_n \, \bar{\sigma} . $$ {#eq:cup-reverse}
符号$\varepsilon_n$是将$n + 1$个字母颠倒的排列的符号，它等于$n(n+1)/2$个相邻元素的对换的乘积。

::: theorem thm:cup-commutative (分次交换性) {lean="none: the statement uses singular cohomology, which Mathlib does not have"}
对于$a \in H^p(X; R)$和$b \in H^q(X; R)$，
$$ a \smile b = (-1)^{p q} \, b \smile a . $$
因此$H^*(X; R)$是分次交换环。$H^*(X, A; R)$也是如此。
:::

::: proof
该计划有四个步骤。

1. 兰兰从@eq:cup-reverse到$\kappa$的映射是一个链映射$C_\bullet(X) \to C_\bullet(X)$。
2. 它与恒等映射链同伦。
3. 在余链上，$\kappa^\sharp \varphi \smile \kappa^\sharp \psi = (-1)^{p q} \kappa^\sharp (\psi \smile \varphi)$。
4. 第2步和第3步得出该定理。

*第1步。* $\bar{\sigma}$中略去顶点$i$的面，略去的是$v_{n-i}$。因此$\partial \kappa \sigma = \varepsilon_n \sum_i (-1)^i \, \sigma | [v_n, \ldots, \hat{v}_{n-i}, \ldots, v_0]$。另外$\kappa \partial \sigma = \varepsilon_{n-1} \sum_j (-1)^j \, \sigma | [v_n, \ldots, \hat{v}_j, \ldots, v_0]$。取$j = n - i$时，两个和式逐项相同，因为$\varepsilon_n = (-1)^n \varepsilon_{n-1}$和$(-1)^{i} = (-1)^{n} (-1)^{n-i}$。

*第2步。* 我们对$n$归纳构造映射$D \colon C_n(X) \to C_{n+1}(X)$，使$\partial D + D \partial = \kappa - 1$成立。这些映射是自然的：对每个映射$f$，$f_\sharp D = D f_\sharp$。在$0$次，$\kappa = 1$，且$D = 0$。令$n \ge 1$，并设$D$已在低于$n$的各次上构造好。令$\iota \colon \Delta^n \to \Delta^n$为恒等映射，它是$\Delta^n$的奇异单纯形，并令$c = \kappa \iota - \iota - D \partial \iota$。则$\partial c = \kappa \partial \iota - \partial \iota - (\kappa \partial \iota - \partial \iota - D \partial \partial \iota) = 0$。单纯形$\Delta^n$是可缩的，所以$H_n(\Delta^n) = 0$（@cor:shom-contractible），从而对某个$b \in C_{n+1}(\Delta^n)$有$c = \partial b$。置$D \iota = b$，并对每个$\sigma \colon \Delta^n \to X$令$D \sigma = \sigma_\sharp b$。因为$\sigma = \sigma_\sharp \iota$且$\kappa$，$\partial$和原来的$D$都与$\sigma_\sharp$可交换，
$$ \partial D \sigma = \sigma_\sharp c = \kappa \sigma - \sigma - D \partial \sigma . $$

*第3步。* 反转单纯形$\overline{\sigma}$的前$q$维面是$\sigma | [v_{p+q}, \ldots, v_p]$，后$p$维面是$\sigma | [v_p, \ldots, v_0]$。因此
$$ (\kappa^\sharp \varphi \smile \kappa^\sharp \psi)(\sigma) = \varepsilon_p \varepsilon_q \, \varphi(\sigma | [v_p, \ldots, v_0]) \, \psi(\sigma | [v_{p+q}, \ldots, v_p]) , $$
$$ \kappa^\sharp (\psi \smile \varphi)(\sigma) = \varepsilon_{p+q} \, \psi(\sigma | [v_{p+q}, \ldots, v_p]) \, \varphi(\sigma | [v_p, \ldots, v_0]) . $$
因为$R$可交换且$(p+q)(p+q+1)/2 = p(p+1)/2 + q(q+1)/2 + p q$，所以两者相差符号$(-1)^{p q}$。

*第4步。* 由第2步和@lem:coh-dual的第1部分，在上同调上$\kappa^* = 1$。设$a = [\varphi]$和$b = [\psi]$。则第3步给出$a \smile b = \kappa^* a \smile \kappa^* b = (-1)^{p q} \kappa^* (b \smile a) = (-1)^{p q} \, b \smile a$。映射$\kappa$和$D$把$A$中的链送到$A$中的链，因此同样的证明对空间对也成立。
:::

对于奇数次的类$a$，定理给出$a \smile a = - a \smile a$，因此$2 (a \smile a) = 0$。在$\mathbb{Z}$上，当$H^{2p}(X)$自由时，这迫使$a \smile a = 0$。模$2$时，符号消失；第10.3节表明，对于$1$次的$a$，$a \smile a \ne 0$可以成立。

## 相对积

如果$\varphi$在子空间$A$的单纯形上为零，那么$\varphi \smile \psi$也为零，因为$A$中的单纯形，其前面一个面在$A$中。因此上积给出乘积
$$ H^p(X, A; R) \times H^q(X; R) \to H^{p+q}(X, A; R) , \qquad H^p(X; R) \times H^q(X, A; R) \to H^{p+q}(X, A; R) . $$
更一般地，设$A$和$B$是$X$的开子集，其中$\varphi$在$A$的单纯形上为零，$\psi$在$B$的单纯形上为零。则$\varphi \smile \psi$在$C_\bullet(A) + C_\bullet(B)$上为零。对$A \cup B$的开覆盖$\{ A, B \}$应用@prop:exc-small-chains，可知$C_\bullet(A) + C_\bullet(B)$到$C_\bullet(A \cup B)$的包含映射诱导同调同构。由五项引理和@cor:coh-quasi-iso，在$C_\bullet(A) + C_\bullet(B)$上为零的余链的上同调是$H^*(X, A \cup B; R)$。这给出相对上积
$$ H^p(X, A; R) \times H^q(X, B; R) \to H^{p+q}(X, A \cup B; R) . $$ {#eq:cup-relative}
它对三元组的映射是自然的，并且在@thm:coh-cohomology-axioms的映射$j^*$之后与绝对乘积一致。对于 CW 复形的子复形$A$和$B$，乘积@eq:cup-relative也存在，因为它们有开邻域，可形变收缩到自身 [@hatcher2002，第 3.2 节]。

::: check chk:cup-product
1. 设$\varphi$和$\psi$是$1$余链。对$2$维单纯形$\sigma$，记$(\varphi \smile \psi)(\sigma)$和$(\psi \smile \varphi)(\sigma)$，并在$\mathbb{R}^2$中找出$\sigma$以及$\varphi$、$\psi$，使它们的取值不同。
2. 对$1$维单纯形上的两个$0$余链检验@eq:cup-leibniz。
3. 对$n = 0, 1, 2, 3, 4$计算$\varepsilon_n$，并对$p = q = 1$检验$\varepsilon_{p+q} = (-1)^{p q} \varepsilon_p \varepsilon_q$。
:::
