---
title: 练习
---

::: exercise exr:grss-four {level=1}
设$G = N \times Q$，其中$N = Q = C_2$，且$A = \mathbb{Z}$。

1. 对$p + q \leq 4$，写出@eq:grss-lhs中的群$E_2^{p,q}$。
2. 若所有微分都是$0$，则对$1 \leq n \leq 4$，它们的阶之积（对$p + q = n$取）等于$\lvert H^n(G, \mathbb{Z}) \rvert$。用$n = 2$和$n = 3$的Künneth定理验证这一点。
:::

::: exercise exr:grss-inflation {level=1}
用交叉同态、且不用谱序列，证明$\operatorname{inf}\colon H^1(Q, A^N) \to H^1(G, A)$是单射，且其像等于到$H^1(N, A)$的限制映射的核。
:::

::: exercise exr:grss-hopf-cyclic {level=1}
由@thm:grss-hopf出发，利用秩为$1$的自由群计算$H_2(C_n, \mathbb{Z})$。然后对$\mathbb{Z}$，使用由$x$和$y$及$R$生成、以$y$为正规子群的自由群$F$进行计算。
:::

::: exercise exr:grss-two-sets {level=1}
设$\mathcal{U}$由两个开集$U$和$V$组成，设$\mathcal{F}$是定义在$X = U \cup V$上的层。写出Čech复形、@eq:grss-cech-spectral的第二页，以及由此得到的短正合序列。与@eq:drvf-mayer-vietoris比较。
:::

::: exercise exr:grss-twenty {level=2}
设$G$是由满足$a \in \mathbb{F}_5^\times$和$b \in \mathbb{F}_5$的映射$x \mapsto ax + b$（定义在$\mathbb{F}_5$上）组成的群。求$1 \leq n \leq 8$的$H^n(G, \mathbb{Z})$。周期是多少？
:::

::: exercise exr:grss-coprime {level=2}
证明 @prop:grss-coprime。
:::

::: exercise exr:grss-free-factor {level=2}
设 $G = H \times \mathbb{Z}$，设 $A$是一个 $G$-模，其中因子 $\mathbb{Z}$作用为恒等。

1. 证明$0 \to H^n(H, A) \to H^n(G, A) \to H^{n-1}(H, A) \to 0$是分裂正合序列。
2. 对所有$n$和$r$，求$H^n(\mathbb{Z}^r, \mathbb{Z})$。
:::

::: exercise exr:grss-leray-cover {level=2}
1. 证明 @cor:grss-leray-cover。
2. 假设仅对$0 < q < m$，$H^q(U_{i_0 \dots i_p}, \mathcal{F}) = 0$成立。在哪些次数上，Čech上同调与层上同调仍然一致？
:::

::: exercise exr:grss-rank-three {level=2}
用@thm:grss-hopf证明$H_2(\mathbb{Z}^3, \mathbb{Z}) \cong \mathbb{Z}^3$。为何该证明得出$H_2(\mathbb{Z}^r, \mathbb{Z}) \cong \mathbb{Z}^{r(r-1)/2}$？
:::

::: exercise exr:grss-finite-fibers {level=2}
设 $X$ 是一个豪斯多夫空间，设 $f\colon X \to Y$ 是一个将闭集映为闭集且纤维有限的连续映射。证明 $R^qf_\ast\mathcal{F} = 0$ 对于 $q > 0$ 和每一个阿贝尔群层 $\mathcal{F}$，使得 $H^n(Y, f_\ast\mathcal{F}) \cong H^n(X, \mathcal{F})$。使用 @prop:drvf-locally-zero。
:::

::: exercise exr:grss-transgression {level=3}
按以下步骤证明@prop:grss-transgression。设$A \to I$是映入一个单射$G$-模的单态射。选取截面$u\colon Q \to G$，满足$u(1) = 1$，并令$f(x, y) = u(x)u(y)u(xy)^{-1} \in N$。令$\varphi \in \operatorname{Hom}_Q(N, A)$。

1. 证明对所有$n \in N$存在$i \in I$和$ni - i = \varphi(n)$，且对所有$x \in Q$有$u(x)i - i \in I^N$。
2. 证明@prop:grss-edges中的第一个连接态射把$\varphi$映为$x \mapsto u(x)i - i$的类的相反数（模$A$，在$H^1(Q, I^N/A)$中）。这个符号来自把$H^1(N, A)$等同于$(I/A)^N$的商。
3. 计算第二个连接态射，并找出$-\varphi(f(x, y))$。
:::

::: exercise exr:grss-dihedral-eight {level=3}
设 $G = D_4$ 和 $N = \{1, r^2, s, sr^2\}$，其中 $r$ 的阶为 $4$，且 $s$ 是一个反射。使用域 $\mathbb{F}_2$ 中的系数以及谱序列的乘积。回想 $H^\ast(N, \mathbb{F}_2) = \mathbb{F}_2[a, b]$，其中 $a$ 和 $b$ 的次数为 $1$。选择它们使得 $a(s) = b(sr^2) = 1$ 和 $a(sr^2) = b(s) = 0$ 成立。

1. 证明$Q = C_2$交换$a$与$b$。求出所有$E_2^{p,q}$的维数，并证明它们在$p + q = n$上的和为$n + 1$。
2. 设$D_8$为阶为$16$的二面体群。则$D_8$对它的中心取模后是$D_4$。证明这个扩张的类$e \in H^2(D_4, \mathbb{F}_2)$在$N$上的限制是$ab$。
3. 证明$a^ib^j + a^jb^i$由$H^\ast(D_4, \mathbb{F}_2)$限制而来。由此得出：所有微分都是$0$，且$\dim H^n(D_4, \mathbb{F}_2) = n + 1$。
:::

::: exercise exr:grss-brauer-maps {level=3}
设$k \subseteq L \subseteq M$、$G$、$N$和$Q$如@prop:grss-brauer所设。设$f$是$G$的一个取值于$M^\times$的归一化余循环，并设$A_f = \bigoplus_{\sigma \in G} Mu_\sigma$是它的交叉积。

1. 证明$L$在$A_f$中的中心化子$C$是$\bigoplus_{\sigma \in N} Mu_\sigma$。这是$f$限制到$N$所得的交叉积。
2. 考察@thm:csa-double-centralizer的证明中子代数$L$的情形，由此得出：作为$L$上的代数，$A_f \otimes_k L \cong M_m(C)$，其中$m = [L : k]$。这说明限制$H^2(G, M^\times) \to H^2(N, M^\times)$是怎样的？
3. 设$H^3(G, M^\times) = 0$。用布拉尔群描述$H^3(Q, L^\times)$。
:::

::: exercise exr:grss-cech-h1 {level=3}
证明@prop:grss-cech-h1。先对$\mathcal{U}$的细化$\mathcal{V}$定义一个映射$\check{H}^1(\mathcal{U}, \mathcal{F}) \to \check{H}^1(\mathcal{V}, \mathcal{F})$，并证明它是单射且与选择无关。
:::

::: exercise exr:grss-evens {level=4 source=evens1961}
埃文斯证明了：对每个有限群$G$和每个素数$\ell$，$H^\ast(G, \mathbb{F}_\ell)$是有限生成环。

1. 设 $P$ 是 $G$ 关于 $\ell$ 的一个 Sylow 子群。假设 $H^\ast(P, \mathbb{F}_\ell)$ 是有限生成分次环 $R \subseteq H^\ast(G, \mathbb{F}_\ell)$ 上的有限生成模，该环的元素次数均为偶数。用 @thm:grco-cor-res 证明 $H^\ast(G, \mathbb{F}_\ell)$ 是有限生成的。
2. 设$P$有中心子群$N = C_\ell$，且$H^\ast(P/N, \mathbb{F}_\ell)$是有限生成的。假设某个类$\zeta \in H^{2m}(P, \mathbb{F}_\ell)$满足$m > 0$，且它限制到$N$后为$t^m$，其中$t$生成$H^2(N, \mathbb{F}_\ell)$。证明：每一页$E_r$都是$H^\ast(P/N, \mathbb{F}_\ell)[\zeta]$上的有限生成模；对某个$r$有$E_r = E_\infty$；且$H^\ast(P, \mathbb{F}_\ell)$是有限生成的。
3. 项目。阅读埃文斯的论文，了解类$\zeta$是如何找到的，以及第一部分是如何应用的。
:::

::: exercise exr:grss-totaro {level=4 source=totaro1996}
设$G$是阿贝尔正规子群$N$与群$Q$的半直积，且$A$是$Q$-模。

1. 证明没有非零的微分@eq:grss-lhs到达行$q = 0$。
2. 设对所有$q \geq 3$有$H^q(N, A) = 0$。哪些微分可以非零？
3. 项目。托塔罗证明：当系数取自$\mathbb{F}_\ell$时，分裂扩张的微分可以非零（这里$N$是阿贝尔的）。阅读他的论文。解释为什么圈积的上同调没有微分，以及为什么斯廷罗德运算在其他情形下是障碍。
:::

::: exercise exr:grss-compute-six {level=2 compute=true}
用条形复形计算$H^n(S_3, \mathbb{Z})$（对$n \leq 3$）以及$\dim H^n(S_3, \mathbb{F}_\ell)$（对$n \leq 4$和$\ell = 2, 3$），例如用`examples/A10/grco`。最后一个微分的矩阵有多大？与@ex:grss-opening比较，并由维数求出$H^4(S_3, \mathbb{Z})$。
:::

::: exercise exr:grss-lean-restriction {level=2 lean=true}
Mathlib 把通胀-限制序列的前三项作为短复形`H1InfRes`。若$0$，则限制到正规子群在$H^1$上是单射。

```lean
import Mathlib

open CategoryTheory Limits groupCohomology

universe u

example {k G : Type u} [CommRing k] [Group G] (A : Rep k G)
    (S : Subgroup G) [S.Normal]
    (h : IsZero (H1InfRes A S).X₁) : Mono (H1InfRes A S).g := by
  sorry
```
:::

::: lean exr:grss-lean-restriction
:::
