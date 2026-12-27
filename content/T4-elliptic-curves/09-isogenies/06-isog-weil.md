---
title: Weil 配对与 Tate 模
---

本节中$n \geq 2$且$p \nmid n$，所以由@prop:isog-deg-n得$E[n] \cong (\mathbb{Z}/n)^2$。@thm:ecff-structure的证明中借用了$E[n]$上的一个配对，其取值是单位根。现在给出它的定义，但只引用它的双线性和非退化性。

## 米勒函数

对$E$中的点$R$和$S$，设$\ell_{R,S}$为过$R$和$S$的直线（若$R = S$则取切线），写成$y - \lambda x - c$。当$R = -S \neq O$时，该直线是竖直线，令$\ell_{R,S} = x - x_R$。对$R \neq O$，令$v_R = x - x_R$，并令$v_O = 1$。固定一个阶为$n$的点$P \in E[n]$。*米勒函数*是
$$ f_{1,P} = 1 , \qquad f_{i+1,P} = f_{i,P} \, \frac{\ell_{iP,P}}{v_{(i+1)P}} \quad (1 \leq i < n) . $$ {#eq:isog-miller}
直线$\ell_{iP,P}$与$E$相交于$iP$、$P$和$-(i+1)P$，且$v_{(i+1)P}$与它相交于$\pm(i+1)P$。因此，新因子在$iP$和$P$处有零点，在$(i + 1)P$和$O$处有极点。由归纳法可知，$f_{i,P}$在$P$处有一个阶数为$i$的零点，在$iP$处有一个极点，在$O$处有一个阶数为$i - 1$的极点。对于$i = n$，我们有$nP = O$，所以$f_{n,P}$在$P$处有一个阶数为$n$的零点，在$O$处有一个阶数为$n$的极点，没有其他零点或极点。

::: definition def:isog-weil-pairing (韦尔配对)
设$P, Q \in E[n]$的阶都是$n$，且$Q \notin \langle P \rangle$。$P$与$Q$的 **Weil 配对** 是
$$ e_n(P, Q) = (-1)^n \frac{f_{n,P}(Q)}{f_{n,Q}(P)} . $$ {#eq:isog-weil}
:::

由于$Q \notin \langle P \rangle$，点$Q$不是@eq:isog-miller中任何因式的零点或极点。也由于$P \notin \langle Q \rangle$，所以商式有定义。下一定理的第一部分将$e_n$推广至整个$E[n]$。

::: theorem thm:isog-weil-properties (Weil 配对的性质)
设$E$是定义在$K$上的椭圆曲线，且$p \nmid n$。设$\mu_n \subseteq \overline{K}^{\times}$为1的$n$次单位根构成的群。

1. $e_n$延伸为一个在$P$和$Q$上双线性的映射$E[n] \times E[n] \to \mu_n$。对于$P \in E[mn]$和$Q \in E[n]$，$e_{mn}(P, Q) = e_n(mP, Q)$。
2. $e_n(P, P) = 1$，所以 $e_n(Q, P) = e_n(P, Q)^{-1}$。
3. 若$e_n(P, Q) = 1$对所有$Q \in E[n]$成立，则$P = O$。数值填入$\mu_n$。
4. 对于每一个$\sigma$关于$\overline{K}$在$K$上的自同构，都有$e_n(\sigma P, \sigma Q) = \sigma(e_n(P, Q))$。
5. 若$\phi : E \to E'$是同态，$P \in E[n]$和$Q' \in E'[n]$，则$e'_n(\phi P, Q') = e_n(P, \hat{\phi}Q')$。特别地，$e_n(\alpha P, \alpha Q) = e_n(P, Q)^{\deg \alpha}$对于$\alpha \in \operatorname{End}(E)$成立。
:::

::: proof
第四部分由定义得出。$E$的系数属于$K$，因此$\sigma$将$P$的直线映射到$\sigma P$的直线。故得$f_{n,\sigma P}(\sigma Q) = \sigma(f_{n,P}(Q))$，且$P$与$Q$互换同样成立。

第5部分的第二个命题由第一个命题推出：$e_n(\alpha P, \alpha Q) = e_n(P, \hat{\alpha}\alpha Q) = e_n(P, Q)^{\deg \alpha}$，由双线性性质可知。第3部分的第二个命题由第一个命题推出。取$E[n]$的一个基$P_1, Q_1$，并设$\zeta = e_n(P_1, Q_1)$。由第1、2部分可知，每一个值都是$\zeta^{ad - bc}$，其中$a, b, c, d$为整数，因此像集为$\langle \zeta \rangle$，其阶数记为$m$。于是对所有$Q$有$e_n(mP, Q) = e_n(P, Q)^m = 1$，故对所有$P \in E[n]$有$mP = O$，且$m = n$。在第2部分中，第二个命题由第一个命题通过展开$e_n(P + Q, P + Q) = 1$得出。

第1部分，以及第2、3、5部分的第一条结论，我们引用[@silverman2009, Propositions III.8.1 and III.8.2]和[@washington2008, Theorem 11.7]。那里的$S$与$T$的配对是$g(X + S)/g(X)$，其中函数$g$满足$g(X)^n = f_{n,T}(nX)$。这个配对是@eq:isog-weil或其逆，见[@miller2004]；所引结论对两者都成立。
:::

对于定义在$\mathbb{F}_q$上的曲线的弗罗贝尼乌斯自同态，第5部分给出$e_n(\varphi P, \varphi Q) = e_n(P, Q)^{\deg \varphi} = e_n(P, Q)^q$。结合双线性性质和第3部分，这就是@thm:ecff-structure所使用的。

::: algorithm alg:isog-miller (用米勒函数表示韦伊配对)
输入：阶为$n$的点$P, Q \in E[n]$，且$Q \notin \langle P \rangle$。
1. 对$(P, Q)$中的$(A, B)$，以及$(Q, P)$：
2. | $h \gets 1$; $R \gets A$
3. | 对于$i = 1, \dots, n - 1$：$h \gets h \cdot \ell_{R,A}(B)/v_{R + A}(B)$；$R \gets R + A$
4. | 记录 $h$ 为 $f_{n,A}(B)$
5. 返回 $(-1)^n f_{n,P}(Q)/f_{n,Q}(P)$
:::

该循环执行$n - 1$步。米勒自己的算法按$n$的二进制位进行，执行$O(\log n)$步[@miller2004]，这使得第7章的MOV攻击成为可能。

```go file=examples/T4/isogeny/miller.go region=miller
// MillerF returns f_{n,P}(Q), where f_{1,P} = 1 and f_{i+1,P} =
// f_{i,P} l_{iP,P}/v_{(i+1)P}. The divisor of f_{n,P} is n(P) - n(O)
// when nP = O.
func MillerF[E any](c *ellcurve.Curve[E], n int, P, Q ellcurve.Point[E]) (E, error) {
    F := c.F
    val, R := F.One(), P
    for i := 1; i < n; i++ {
        if R.Inf {
            return val, ErrOrder
        }
        s, err := step(c, R, P, Q)
        if err != nil {
            return val, err
        }
        if F.Equal(s, F.Zero()) {
            return val, ErrDependent
        }
        val = F.Mul(val, s)
        if R, err = c.Add(R, P); err != nil {
            return val, err
        }
    }
    if !R.Inf {
        return val, ErrOrder
    }
    return val, nil
}

```

取$\mathbb{F}_7$上的$y^2 = x^3 + 2$。它有9个点：$O$、$(0, 3)$、$(0, 4)$、$(3, 1)$、$(3, 6)$、$(5, 1)$、$(5, 6)$、$(6, 1)$、$(6, 6)$，每个点的阶都整除3，所以$E(\mathbb{F}_7) = E[3]$。令$P = (0, 3)$，$Q = (3, 1)$，则$P + Q = (6, 1)$。由于$2P = -P$，所以$\ell_{2P,P} = v_{2P}$，因此$f_{3,P} = \ell_{P,P}$是点$P$处的切线。该处斜率为$3x_P^2/(2y_P) = 0$，所以$f_{3,P} = y - 3$。点$Q$处切线的斜率为$27/2 = 3$，所以$f_{3,Q} = y - 3x + 1$。于是
$$ e_3(P, Q) = - \frac{f_{3,P}(Q)}{f_{3,Q}(P)} = - \frac{1 - 3}{3 - 0 + 1} = \frac{2}{4} = 4 , $$
在$\mathbb{F}_7$中，1的一个本原立方根。由双线性性质$e_3(aP + bQ, cP + dQ) = 4^{ad - bc}$，且@fig:isog-weil给出了三个点上的值。

::: figure fig:isog-weil {fig=t4-isog-weil width=0.55}
$e_3(S, T)$在$y^2 = x^3 + 2$上关于$\mathbb{F}_7$的值，对于$S$和$T$在$P = (0, 3)$中的$Q = (3, 1)$与$P + Q = (6, 1)$。对角线上的值为1，其余六个位置的值为$4$和$2$，每种值各出现三次。
:::

::: proposition prop:isog-roots-of-unity (挠点强制产生单位根)
若$E[n] \subseteq E(K)$且$p \nmid n$，则$\mu_n \subseteq K$。因此，当$n \geq 3$时$E[n] \not\subseteq E(\mathbb{Q})$成立；当$E[n] \subseteq E(\mathbb{F}_q)$且$p \nmid n$时，$n \mid q - 1$成立。
:::

证明是 @exr:isog-roots-of-unity。在上面的例子中，$3 \mid 7 - 1$。

## 塔特模

设$\ell \neq p$为质数。映射$\ell : E[\ell^{k+1}] \to E[\ell^k]$是满射的，因为$E[\ell^{k+1}] \cong (\mathbb{Z}/\ell^{k+1})^2$。

::: definition def:isog-tate-module (塔特模)
**塔特模** of $E$ at $\ell$是逆极限
$$ T_\ell(E) = \varprojlim E[\ell^k] = \{ (P_1, P_2, \dots) : P_k \in E[\ell^k], \ \ell P_{k+1} = P_k \} , $$
具有分量相加运算。它是$\mathbb{Z}_\ell$-模：对$\mathbb{Z}_\ell = \varprojlim \mathbb{Z}/\ell^k$中的$c = (c_k)$，定义$c(P_k) = (c_kP_k)$。
:::

取$E[\ell]$的一组基$P_1, Q_1$。给定$E[\ell^k]$的一组基$P_k, Q_k$，选取$P_{k+1}, Q_{k+1}$，使$\ell P_{k+1} = P_k$且$\ell Q_{k+1} = Q_k$，于是$\ell^kP_{k+1} = P_1$且$\ell^kQ_{k+1} = Q_1$。由它们生成的群$H$满射到$E[\ell^k]$，并包含核$E[\ell]$，所以$\#H = \ell^{2k + 2}$且$H = E[\ell^{k+1}]$。对于这些相容的基，$(c_k, d_k) \mapsto (c_kP_k + d_kQ_k)$是同构$\mathbb{Z}_\ell^2 \to T_\ell(E)$。@fig:isog-tate-tower画出了$\ell = 2$时的前三个群。

::: figure fig:isog-tate-tower {fig=t4-isog-tate-tower width=0.9}
$E[2]$、$E[4]$、$E[8]$这几个群排在$T_2(E)$后面，分别画成4、16、64个点的网格，其中$(a, b)$代表$aP_k + bQ_k$。两个箭头表示乘以2。每个网格中4个有色点构成$E[2]$。
:::

现在设$E$定义在$\mathbb{Q}$上，且$\sigma$属于@sec:igal-absolute的绝对伽罗瓦群$G_{\mathbb{Q}}$。它与群运算交换，因此作为$\mathbb{Z}_\ell$-线性映射作用在$T_\ell(E)$上。它在上述基下的矩阵（以像为列）是$\rho_\ell(\sigma) \in \operatorname{GL}_2(\mathbb{Z}_\ell)$。

::: proposition prop:isog-galois-gl2 (对塔特模的伽罗瓦表示)
映射$\rho_\ell : G_{\mathbb{Q}} \to \operatorname{GL}_2(\mathbb{Z}_\ell)$是同态。它关于@def:igal-krull的克鲁尔拓扑和$\ell$-进拓扑连续，并且满足$\det \rho_\ell = \chi_\ell$。这里，分圆特征$\chi_\ell$是把$G_{\mathbb{Q}} \to \operatorname{Gal}(\mathbb{Q}(\zeta_{\ell^\infty})/\mathbb{Q})$与@thm:igal-cyclotomic到$\mathbb{Z}_\ell^{\times}$的同构复合所得的映射。
:::

::: proof
该作用由群自同构给出，所以$\rho_\ell$是同态。$\operatorname{GL}_2(\mathbb{Z}_\ell)$的基本开子群是与$I$模$\ell^k$同余的矩阵。它们的原像是$\operatorname{Gal}(\overline{\mathbb{Q}}/\mathbb{Q}(E[\ell^k]))$，按@def:igal-krull的意义是开集，因为$\mathbb{Q}(E[\ell^k])$是有限的，且由@prop:ctor-galois-torsion可知它在伽罗瓦意义下是伽罗瓦扩张。

设$\zeta_k = e_{\ell^k}(P_k, Q_k)$，由@thm:isog-weil-properties的第3部分，它是1的一个本原$\ell^k$次单位根。若$\sigma P_k = aP_k + cQ_k$且$\sigma Q_k = bP_k + dQ_k$，由第1、2、4部分可得
$$ \sigma(\zeta_k) = e_{\ell^k}(aP_k + cQ_k, \ bP_k + dQ_k) = \zeta_k^{ad - bc} . $$
由第一部分的两个命题可知，$\zeta_{k+1}^\ell = e_{\ell^{k+1}}(P_{k+1}, Q_k) = e_{\ell^k}(P_k, Q_k) = \zeta_k$。因此，$\det \rho_\ell(\sigma)$是$\mathbb{Z}_\ell^{\times}$中使$\sigma$作用于所有$\ell$次单位根的元素，即$\chi_\ell(\sigma)$。
:::

::: check chk:isog-weil
1. 在$\mathbb{F}_7$的例子中，求$e_3(2P, Q)$和$e_3(P + Q, P - Q)$。
2. 兰兰可以$E[4] \subseteq E(\mathbb{F}_{13})$吗？本可以$E[4] \subseteq E(\mathbb{F}_{11})$吗？
3. 对于复共轭$c$，求$\det \rho_\ell(c)$。
:::
