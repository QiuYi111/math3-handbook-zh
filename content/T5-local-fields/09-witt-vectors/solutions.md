---
title: 答案与解法
---

## 自我检测

::: answer chk:lwit-opening
1. 和是 $\frac15(6^5 - 2 \cdot 3^5) = 6 \cdot 243$，所以 $c = -1458 = 2$。这个图形对 $(3, 3)$ 有 $2$。
2. 对于奇数 $p$，$i$ 和 $p - i$ 项相互抵消，因为 $\beta = -\alpha$。对于 $p = 2$，我们有 $-a = a$ 和 $c = a$：确实 $[a] + [a] = 2[a]$。
3. $7 = 1 - 3 + 9$ 和 $10 = 1 + 9$，以及 $17 = -1 - 9 + 27$。
:::

::: answer chk:lwit-polynomials
1. $w_3 = X_0^8 + 2X_1^4 + 4X_2^2 + 8X_3$.
2. 由费马小定理$x \equiv x^p$模$p$。我们得到$x_0 = 3$，然后$9 + 2x_1 = 3$和$x_1 = -3$，再得到$81 + 18 + 4x_2 = 3$和$x_2 = -24$。
3. 第一个不行，因为 $9 - 3 = 6$ 不能被 $4$ 整除。第二个可以，由 @lem:lwit-congruence 可知。它属于 $x = (3, 0, 0, \ldots)$。
:::

::: answer chk:lwit-ring
1. 在$\mathbb{F}_4$上，和是$(0, 1)$，积是$(1, 0)$。在$\mathbb{Z}$上，和是$(2, 1)$，积是$(1, 4)$。
2. $w_n(1) = 1^{p^n} + 0$。向量是 $(0, 1, 0, 0, \ldots)$。
3. 它只有一个元素，因此是零环。
:::

::: answer chk:lwit-frobenius
1. $V(1) = (0, 1, 0, \ldots) = p$，且 $V(1)^2 = pV(1) = (0, 0, 1, 0, \ldots) = p^2$。
2. $3 = (0, 1, 0, \ldots)$ 和 $9 = (0, 0, 1, 0, \ldots)$ 在 $W(\mathbb{F}_3)$ 中。在 $W(\mathbb{Z})$ 中我们需要 $27 + 3x_1 = 3$，所以 $3 = (3, -8, \ldots)$。
3. $Vx$包含$x$的所有组成部分。$F$是单射当且仅当$a^p = 0$在$A$中蕴含$a = 0$，即$A$没有非零幂零元素。
:::

::: answer chk:lwit-perfect
1. $\mathbb{F}_9$和$\mathbb{F}_p \times \mathbb{F}_p$。在$\mathbb{F}_p[t]$中，元素$t$没有$p$次方根，而在最后一个环$t^p = 0$。
2. 它是严格 $p$-环 $\mathbb{Z}_p \times \mathbb{Z}_p$，其剩余环就是该环。
3. 两个，每个同态 $\mathbb{F}_4 \to \mathbb{F}_{16}$ 对应一个。
:::

::: answer chk:lwit-mixed
1. 对于 $\Pi = \sqrt2$，$k = \mathbb{F}_4$、$e_K = 2$、 $K_0 = \mathbb{Q}_2(\sqrt5)$ 和 $x^2 - 2$。
2. 它会将$p \cdot 1 = 0$映射到$p \neq 0$。
3. 一个。这里 $\mathcal{O}_K = W(k)$，而 $W(h)$ 是唯一的提升。它与逆映射 $W(h^{-1})$ 互为双射。
:::

::: answer chk:lwit-computing
1. $p^n$。@prop:lwit-weight 的证明对 $X_i$ 中的权成立，不需要 $Y_i$。
2. $[2] = 8$ 在 $\mathbb{Z}/9$ 中，所以 $s = 16 = 7$。然后 $a_0 = 1$、$s = (7 - 1)/3 = 2$ 和 $a_1 = 2$。输出是 $(1, 2^3) = (1, 2)$。
3. 输出是$W_n(\mathbb{F}_q)$中的和，其定义不使用$g$。
:::

::: answer chk:lwit-artin-schreier
1. $\wp(\mathbb{F}_p) = 0$，因此条件是 $a_0 \neq 0$。该域有 $p^{p^n}$个元素。
2. $y_0 = 0$，且 $y_1^2 + y_1 = t^{-1}$。次数是 $2$。
3. 只有 $K(y_0)$，因为阶为 $4$ 的循环群只有一个阶为 $2$ 的子群。
:::

::: answer chk:lwit-view
1. 它是 $\lim 2^{p^j} = [2]$；当 $p$ 为奇数时，它是单位根；当 $p = 2$ 时，它是 $0$。所以它不是 $2$，该映射也不是可加的。
2. 具有相同根的序列 $(p^{1/p}, p^{1/p^2}, \ldots)$。
3. 不是。向量 $[p^\flat] - p$的第一个分量是 $p^\flat \neq 0$。
:::

## 练习题

::: solution exr:lwit-add-three
$S_0 = 2$和$S_1 = 0 + 0 - 1 - 1 = 1$，所以和是$(2, 1)$。它在$1 + 1 = 2$中是$\mathbb{Z}/9$。测试：$(2, 1) = [2] + 3[1]$，而$[2] = 2^3 = 8$得到$8 + 3 = 11 = 2$。
:::

::: solution exr:lwit-ghost-teichmuller
$w_n([a]) = a^{p^n}$。对于 $[a] + [-a]$，鬼分量是 $a^{p^n} + (-a)^{p^n}$。当 $p$ 为奇数时，它是 $0$。对于 $p = 2$，当 $n = 0$ 时它是 $0$，当 $n \geq 1$ 时它是 $2a^{2^n}$。对于 $a = 1$ 和 $p = 2$，我们需要 $x_0 = 0$ 和 $x_0^2 + 2x_1 = 2$，所以第一个分量是 $(0, 1)$。
:::

::: solution exr:lwit-z-four
规则是 $(a, b) + (a', b') = (a + a', b + b' + aa')$。

| $+$ | $(0,0)$ | $(1,0)$ | $(0,1)$ | $(1,1)$ |
| --- | --- | --- | --- | --- |
| $(0,0)$ | $(0,0)$ | $(1,0)$ | $(0,1)$ | $(1,1)$ |
| $(1,0)$ | $(1,0)$ | $(0,1)$ | $(1,1)$ | $(0,0)$ |
| $(0,1)$ | $(0,1)$ | $(1,1)$ | $(0,0)$ | $(1,0)$ |
| $(1,1)$ | $(1,1)$ | $(0,0)$ | $(1,0)$ | $(0,1)$ |

$1 = (1, 0)$ 的倍数是 $(1, 0), (0, 1), (1, 1), (0, 0)$。因此 $(a, b) \mapsto a + 2b$ 在 $a, b \in \{0, 1\}$ 上给出到 $\mathbb{Z}/4$ 的同构。
:::

::: solution exr:lwit-two
$2 = (0, 1, 0, \ldots)$。$F$ 是恒等映射，所以 $F(2) = 2$。$V(2) = (0, 0, 1, 0, \ldots) = 4$。由 @eq:lwit-expansion，$1 + V(2) = [1] + V^2[1] = (1, 0, 1, 0, \ldots) = 5$。
:::

::: solution exr:lwit-product-one
$X_0^pY_0^p + pP_1 = (X_0^p + pX_1)(Y_0^p + pY_1)$给出$P_1 = X_0^pY_1 + X_1Y_0^p + pX_1Y_1$。对于$pA = 0$我们需要$(a, b)(a', b') = (aa', a^pb' + a'^pb) = (1, 0)$。所以$a' = a^{-1}$和$b' = -a^{-2p}b$。
:::

::: solution exr:lwit-s-two
我们需要$4S_2 = X_0^4 + Y_0^4 + 2X_1^2 + 2Y_1^2 + 4X_2 + 4Y_2 - S_0^4 - 2S_1^2$。在这里
$$ X_0^4 + Y_0^4 - (X_0 + Y_0)^4 = - 4X_0^3Y_0 - 6X_0^2Y_0^2 - 4X_0Y_0^3 , $$
$$ 2X_1^2 + 2Y_1^2 - 2S_1^2 = - 4X_1Y_1 + 4X_0X_1Y_0 + 4X_0Y_0Y_1 - 2X_0^2Y_0^2 . $$
我们相加并除以 $4$：
$$ S_2 = X_2 + Y_2 - X_1Y_1 + X_0X_1Y_0 + X_0Y_0Y_1 - X_0^3Y_0 - 2X_0^2Y_0^2 - X_0Y_0^3 . $$
当 $X_1 = X_2 = Y_1 = Y_2 = 0$ 时，这是 @eq:lwit-s-two-short。对于 $(1, 1, 1) + (1, 0, 0)$，我们得到 $S_0 = 0$、$S_1 = 1 + 0 - 1 = 0$ 和 $S_2 = 1 + 1 - 1 - 2 - 1 = -2 = 0$。在 $\mathbb{Z}/8$ 中，这是 $7 + 1 = 0$。
:::

::: solution exr:lwit-p-invertible
对于给定的 $u_n$，我们依次对 $x_n$ 求解 $u_n = w_n(x_0, \dots, x_n)$，每一步都除以 $p^n$。因此 $w$ 是双射，并且是同态。$F$ 对应 $(u_0, u_1, \ldots) \mapsto (u_1, u_2, \ldots)$，$V$ 对应 $(u_0, u_1, \ldots) \mapsto (0, pu_0, pu_1, \ldots)$。$W(\mathbb{Q}) \cong \mathbb{Q}^{\mathbb{N}}$ 不是整环，因为 $\mathbb{Q}^{\mathbb{N}}$ 中的 $(1, 0, 0, \ldots)$ 和 $(0, 1, 0, \ldots)$ 的乘积是 $0$。
:::

::: solution exr:lwit-torsion
$2[x] = (0, x^2, 0, \ldots) = 0$。一般地，$py = 0$ 表示对所有 $i$ 都有 $y_i^p = 0$。如果 $A$ 没有非零幂零元素，那么 $y = 0$。否则，取 $a \neq 0$ 和 $a^{p^r} = 0$，使 $r \geq 1$ 最小。对于 $b = a^{p^{r - 1}}$，我们有 $b \neq 0$ 和 $b^p = 0$，所以 $p[b] = 0$。
:::

::: solution exr:lwit-units
1. 由 $V^i(x)z = V^i(x\,F^i(z))$ 和 $FV = VF$ 可知，乘积 $V^i(x)V^j(y)$ 记为 $V^i(x\,V^jF^i(y))$，且 $x\,V^jF^i(y) \in V^jW(A)$，因为这是一个理想。
2. 若 $xy = 1$，则 $x_0y_0 = 1$。反过来，设 $x_0$ 是单位。$x[x_0^{-1}]$ 的第一个分量是 $1$，所以这是 $1 - z$ 与 $z \in VW(A)$ 的乘积。由第 1 部分，$z^j \in V^jW(A)$。和 $1 + z + \dots + z^{j}$ 的分量在不超过 $j$ 的指标处固定，因此它们定义一个向量 $u$。接着 $(1 - z)u - 1$ 属于所有 $V^jW(A)$，并且是 $0$。
3. $x_0 \neq 0$，其余分量自由：$(q - 1)q^{n - 1}$。
:::

::: solution exr:lwit-v-additive
由@eq:lwit-ghost-v可知，$V(x + y)$与$V(x) + V(y)$的幽灵成分分别为$0$和$p\,w_{n - 1}(x) + p\,w_{n - 1}(y)$。取$x = (X_0, X_1, \ldots)$与$y = (Y_0, Y_1, \ldots)$关于$\mathbb{Z}[X_0, \ldots, Y_0, \ldots]$的商，其中幽灵映射是单射的。因此得$V(x) + V(y) = V(x + y)$，且下标为$n$的成分即为所求。对于积，我们有$V(x)V(y) = pV(xy)$，而这并非$V(xy)$。因此不存在这样的规则。已知$P_1(0, X_0; 0, Y_0) = pX_0Y_0$，且$P_0 = X_0Y_0$。
:::

::: solution exr:lwit-f-minus-one
设 $a \in W(\bar{\mathbb{F}}_p)$。如同 @thm:lwit-artin-schreier 的第 1 部分，方程 $F(y) = y + a$ 的分量是 $y_i^p - y_i = a_i + Q_i$，其中 $Q_i$ 只依赖于下标更小的分量。我们在代数闭域 $\bar{\mathbb{F}}_p$ 中依次求解它们。核由对所有 $i$ 都满足 $y_i^p = y_i$ 的 $y$ 构成，这就是 $W(\mathbb{F}_p) = \mathbb{Z}_p$。在 $W(\mathbb{F}_p)$ 上，该映射是 $0$。
:::

::: solution exr:lwit-domain
设 $x, y \neq 0$。将 $x = V^m(x')$ 和 $y = V^n(y')$ 分别写成含 $x'_0 \neq 0$ 和 $y'_0 \neq 0$ 的形式。由 $V(u)z = V(uF(z))$ 和 $FV = VF$，
$$ V^m(x')V^n(y') = V^m\big(x'\,V^nF^m(y')\big) = V^{m + n}\big(F^n(x')F^m(y')\big) . $$
$F^n(x')F^m(y')$ 的第一个分量是 $x_0'^{p^n}y_0'^{p^m} \neq 0$，且 $V$ 是单射。所以 $xy \neq 0$。对于 $x = 1$，我们有 $p = V(1) \neq 0$，因此特征为 $0$：它是 $0$ 或素数 $r$。对于 $r \neq p$，元素 $r = r \cdot 1$ 在 $A$ 中的第一个分量是 $r \neq 0$。
:::

::: solution exr:lwit-section
1. $\varphi(x) \equiv x^p$ 模 $p$，且 $p$ 在 $\mathcal{O}$ 中不是零因子。序列 $u_n = \varphi^n(x)$ 满足 $u_n = \varphi(u_{n - 1})$。所以 @lem:lwit-dwork 恰好给出一个向量 $s(x)$。鬼映射是单射，且 $x \mapsto (\varphi^n(x))_n$ 是环同态，所以 $s$ 是环同态。由 $w_0(s(x)) = x$ 可知，它是单射。
2. 复合映射将 $x$ 映为一个向量，其第一个分量是 $x$ 模 $p$。将其与同构 $W(k) \to \mathcal{O}$ 复合。由 @thm:lwit-universal，在 $k$ 上保持恒等映射的 $W(k) \to \mathcal{O}$ 的唯一同态就是这个同构，因此 $\mathcal{O} \cong W(k)$ 在 $k$ 上保持恒等映射的唯一自同态就是恒等映射。
3. $x_0 = p$ 和 $p^p + px_1 = \varphi(p) = p$。所以 $s(p) = (p, 1 - p^{p - 1}, \ldots)$。
:::

::: solution exr:lwit-not-noetherian
1. $V(x)V(y) = pV(xy) = V(pxy)$，且$V$是可加的。因此，此类乘积的和是$V(pW(k))$的元素。
2. 设 $n \geq 2$ 和 $y = V^n[b] \in V^nW(k)$。若 $M_{n + 1} = M_n$，则 $y = V^{n + 1}(z) + V(pz')$。由于 $V$ 是单射，故 $V^{n - 1}[b] - V^n(z) = pz'$。由 @eq:lwit-expansion，左边下标为 $n - 1 \geq 1$ 的分量是 $b$。右边每个正下标的分量都是 $p$ 次幂。这与左边矛盾。
3. $\mathfrak{a}/\mathfrak{a}^2$ 是 $W(k)/\mathfrak{a} = k$ 上的向量空间，而 $M_n$ 是子空间，因为 $V^nW(k)$ 是理想。它们构成无限严格递减链。所以维数是无限的；但有限生成理想会给出有限维数。
:::

::: solution exr:lwit-fixed-vectors
设 $k = \bar{\mathbb{F}}_p$ 和 $\bar M = M/pM$。映射 $\Phi$ 在 $\bar M$ 上诱导一个双射加法映射，满足 $\Phi(cm) = c^p\Phi(m)$。

1. 令$m \neq 0$代入$\bar M$。若$\Phi(m) = cm$，则$c \neq 0$，且$um$对$u^{p - 1} = c^{-1}$固定。否则$m, \Phi(m)$是基，且$\Phi^2(m) = \alpha m + \beta\Phi(m)$。这里$\alpha \neq 0$：否则$\Phi(\Phi(m)) = \Phi(\beta^{1/p}m)$且$\Phi(m) = \beta^{1/p}m$。向量$um + v\Phi(m)$固定当且仅当$u = \alpha v^p$且$v = u^p + \beta v^p$，即$\alpha^pv^{p^2} + \beta v^p - v = 0$。该多项式导数为$-1$，因此有$p^2$个不同的根，至少有一个不是$0$。所以存在一个固定的向量$e_1 \neq 0$。同样地，$\bar M/ke_1$也有非零固定向量。设$e_2$为一个提升。则$\Phi(e_2) = e_2 + ce_1$，且$e_2 + ue_1$与$u^p - u = -c$固定。
2. 提升$e_1, e_2 \in M$是$M$的一个基，因为从给定基变换的行列式在模$p$下是单位元。假设$\Phi(e_i) = e_i + p^r\delta_i$满足$r \geq 1$。对于$e_i' = e_i + p^r\eta_i$，有$\Phi(e_i') - e_i' = p^r(\delta_i + \Phi(\eta_i) - \eta_i)$。在$\bar M$的固定基下，映射$\Phi - 1$在两个坐标上都是$u \mapsto u^p - u$的映射，因此是满射。我们选择$\eta_i$，使得括号落在$pM$中。当$r \to \infty$取极限时，得到一个固定基。
3. 对于一个固定的基底 $\Phi(x_1e_1 + x_2e_2) = F(x_1)e_1 + F(x_2)e_2$。由 @exr:lwit-f-minus-one可知，向量被确定当且仅当 $x_1, x_2 \in \mathbb{Z}_p$。
:::

::: solution exr:lwit-upper-breaks
@exr:lrmg-artin-schreier的证明仅用到右边的赋值。它表明：若$E$是特征为$p$的局部域，且$z^p - z = c$满足$v_E(c) = -m$、$m \geq 1$和$p \nmid m$，则$E(z)/E$是次数为$p$的全分歧扩张，断裂点为$m$，且$v_{E(z)}(z) = -m$。

1. 所以$K_1/K$是次数为$p$的全分歧扩张，断裂点为$m_0$。由@thm:lwit-artin-schreier知$K(y)/K$是$p^2$次循环扩张。设$G = \mathbb{Z}/p^2$为其群，$H = p\mathbb{Z}/p^2$为$K(y)/K_1$的群。由@thm:lrmg-upper知$G^vH = G$当且仅当$v \leq m_0$，且$G^vH = G$蕴含$G^v = G$。因此第一个上断裂点是$m_0$。特别地，$G_0 = G$。
2. 设 $a_1 = 0$。由 @eq:lwit-s-one
$$ y_1^p - y_1 = - \sum_{i = 1}^{p - 1} \frac1p\binom pi\, y_0^ia_0^{p - i} . $$
在$K_1$中，$y_0$与$a_0$的赋值分别为$-m_0$和$-pm_0$。含$i = 1$的项赋值最小，为$-l$，其中$l = m_0(p^2 - p + 1)$，且$p \nmid l$。因此，$H$的断裂点为$l > m_0$。由于$H_u = G_u \cap H$，$G$的下断裂点为$m_0$和$l$，且当$m_0 < u \leq l$时$G_u = H$。第二个上断裂点是
$$ \varphi_{K(y)/K}(l) = m_0 + \frac{l - m_0}p = p\,m_0 . $$
3. 设$E$为对应$[a_0]$与对应$V[a_1]$的扩张的复合，且$\Gamma = \operatorname{Gal}(E/K)$。设$\chi', \chi'': \Gamma \to \mathbb{Z}/p^2$为两个方程的解$z$所对应的同态$\sigma \mapsto \sigma(z) - z$。由于$\wp$是可加的，$\chi = \chi' + \chi''$属于$a$，且由@thm:lrmg-upper得$\chi(\Gamma^v) = G^v$。由第2部分知，$\chi'(\Gamma^v) = 0$当且仅当$v > pm_0$。若$a_1 \neq 0$，则$V[a_1]$的扩张由$z_1^p - z_1 = a_1$给出，因此$\chi''(\Gamma^v) = 0$当且仅当$v > m_1$。若$a_1 = 0$，则$\chi'' = 0$。设$w = \max(pm_0, m_1)$。对$v > w$，得到$G^v = 0$。由于$p \nmid m_1$或$m_1 = 0$，有$pm_0 \neq m_1$。因此当$v = w$时，$\Gamma^w$上两个同态中恰有一个为零，且$G^w \neq 0$。故$w$是最后一个断裂点，由第1部分知第一个断裂点是$m_0$。
:::

::: solution exr:lwit-compute
@alg:lwit-polynomials给出了表格。

| $n$ | $0$ | $1$ | $2$ | $3$ | $4$ |
| --- | --- | --- | --- | --- | --- |
| $S_n$的项 | $2$ | $3$ | $8$ | $40$ | $454$ |
| 系数的最大绝对值 | $1$ | $1$ | $2$ | $12$ | $992$ |
| $\mathbb{F}_2$上的项 | $2$ | $3$ | $5$ | $9$ | $17$ |

在$W(\mathbb{F}_2) = \mathbb{Z}_2$中，各分量就是二进制位。所以$\mathbb{F}_2$上$S_n = x_n + y_n + c_n$，其中二进制进位数满足$c_0 = 0$，$c_{n + 1} = x_ny_n + c_nx_n + c_ny_n$。若$c_n$有$r$项，则$c_{n + 1}$有$2r + 1$项。所以$c_n$有$2^n - 1$项，而$S_n$有$2^n + 1$项。
:::

::: solution exr:lwit-lean
```lean
import Mathlib.RingTheory.WittVector.Compare
import Mathlib.RingTheory.WittVector.Identities

open WittVector

variable (p : ℕ) [Fact p.Prime]

theorem witt_iso : Nonempty (WittVector p (ZMod p) ≃+* ℤ_[p]) :=
  ⟨WittVector.equiv p⟩

theorem equiv_verschiebung (x : WittVector p (ZMod p)) :
    WittVector.equiv p (verschiebung x) = p * WittVector.equiv p x := by
  have h : verschiebung x = x * p := by
    rw [← verschiebung_frobenius, frobenius_zmodp]
  rw [h, map_mul, map_natCast, mul_comm]
```
规则 $VF = p$ 在特征 $p$ 下成立，且 $F$ 在 $W(\mathbb{F}_p)$ 上是恒等映射。因此，$V$ 是乘以 $p$ 的运算。
:::
