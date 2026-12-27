---
title: 子群
---

## 限制

设$H$是$G$的一个子群，设$P \to \mathbb{Z}$是$\mathbb{Z}[G]$上的一个投射解析。环$\mathbb{Z}[G]$是自由左$\mathbb{Z}[H]$-模，每个陪集$Hx$中有一个基元素。因此$P$也是$\mathbb{Z}[H]$上的一个投射解析。$G$-模的同态也是$H$-模的同态，所以
$$ \operatorname{Hom}_G(P, A) \subseteq \operatorname{Hom}_H(P, A) . $$ {#eq:grco-restriction}
**限制**映射$\operatorname{res}\colon H^n(G, A) \to H^n(H, A)$是该包含映射在上同调上诱导的映射。在$0$次上，它是包含映射$A^G \subseteq A^H$。$H$的 bar 解析是$G$的 bar 解析的子复形，且该包含是$\mathbb{Z}[H]$上解析之间的映射。因此在上链上，$\operatorname{res}$把一个定义在$G^n$上的函数限制到$H^n$上。它与连接映射可交换，因为@eq:grco-restriction在$A$中是自然的。若$f$是$E$作为$G$对$A$的扩张的因子集，则它的限制属于$E$的子群$\pi^{-1}(H)$，该子群是$A$作为$H$对【??】的扩张。

## 沙皮罗引理

现在设 $B$ 是一个 $H$-模。**余诱导模**是一个 $G$-模
$$ \operatorname{Coind}_H^G B = \operatorname{Hom}_H(\mathbb{Z}[G], B) = \{ \varphi\colon G \to B : \varphi(hx) = h\varphi(x) \text{ for } h \in H \} , \qquad (g\varphi)(x) = \varphi(xg) . $$ {#eq:grco-coinduced}
这样的$\varphi$由它在陪集$Hx$的代表元上的取值决定，因此$\operatorname{Coind}_H^GB$是$B$的若干副本的乘积，每个陪集对应一个副本。群$G$移动这些副本（@fig:grco-shapiro）。当$H = 1$时，它是所有函数$G \to B$构成的模。下一个定理称为**沙皮罗引理**。

::: figure fig:grco-shapiro {fig=a10-grco-shapiro width=0.95}
$G = C_6$与$H = \{1, s^3\}$的余诱导模，带有平凡的$H$-模$B$。其中的函数在$H$的每个陪集上为常数，因此由三个值构成。生成元$s$使这些值循环移动。一个被$G$固定的函数只有一个值，该值是$B$中的一个元素。
:::

::: theorem thm:grco-shapiro (沙皮罗引理)
设$H$是$G$的一个子群，设$B$是$H$-模。对所有$n$
$$ H^n(G, \operatorname{Coind}_H^G B) \cong H^n(H, B) , \qquad H_n(G, \mathbb{Z}[G] \otimes_H B) \cong H_n(H, B) . $$
第一个同构是限制在$H$上，接着是$H$-模同态$\varphi \mapsto \varphi(1)$的映射。
:::

::: proof
设$P \to \mathbb{Z}$是$\mathbb{Z}[G]$上的投射解析。对$\Phi \in \operatorname{Hom}_G(P_n, \operatorname{Coind}_H^GB)$，定义$\Psi(p) = \Phi(p)(1)$。这是$H$-线性的，因为$\Phi(hp)(1) = (h\Phi(p))(1) = \Phi(p)(h) = h\Phi(p)(1)$。反过来，设$\Psi$是$H$-线性的，并令$\Phi(p)(x) = \Psi(xp)$。则$\Phi(p)(hx) = h\Phi(p)(x)$，且$\Phi(gp)(x) = \Psi(xgp) = (g\Phi(p))(x)$。这两个对应互为逆映射，因为$\Phi(p)(x) = (x\Phi(p))(1) = \Phi(xp)(1)$。它们与微分可交换。因此复形$\operatorname{Hom}_G(P, \operatorname{Coind}_H^GB)$和$\operatorname{Hom}_H(P, B)$同构，且该同构就是最后一条结论中的同构。对于同调，$P \otimes_G (\mathbb{Z}[G] \otimes_H B) = P \otimes_H B$。
:::

::: lean thm:grco-shapiro
:::

::: corollary cor:grco-coinduced-acyclic (余诱导模是上同调平凡的) {lean="none: the proof is long and is left to a later pass"}
所有函数$G \to B$构成的模$\operatorname{Coind}_1^GB$满足：当$n \geq 1$时，$H^n = 0$。由$a \mapsto (x \mapsto xa)$，每个$G$-模$A$都是$\operatorname{Coind}_1^GA$的子模。
:::

::: proof
平凡群的上同调在正上同调次数上为$0$。该映射是单射，因为由$x = 1$可得$a$。它是$G$-线性的，因为$ga$变为$x \mapsto xga$。
:::

因此可以转换次数：当$n \geq 2$时，$H^n(G, A) \cong H^{n-1}(G, \operatorname{Coind}_1^GA/A)$（@prop:drvf-shifting）。设指数$[G : H]$有限。对$b \in B$，取这样的函数：在每个$h \in H$处取值为$hb$，在$H$之外取值为$0$。这些函数构成$B$的一个副本，它的平移给出同构$\mathbb{Z}[G] \otimes_H B \cong \operatorname{Coind}_H^GB$。特别地，置换模$\mathbb{Z}[G/H]$满足$H^n(G, \mathbb{Z}[G/H]) \cong H^n(H, \mathbb{Z})$。

## 余限制

若$H$的指数为有限，则存在反向映射。对于$a \in A^H$，元素$\sum_{gH \in G/H} ga$与代表元无关，且$G$保持其不变。同样地，设$f \in \operatorname{Hom}_H(P_n, A)$，并定义
$$ (\operatorname{Tr} f)(p) = \sum_{gH \in G/H} g f(g^{-1}p) . $$ {#eq:grco-transfer}
若将$g$替换为满足$h \in H$的$gh$，则得$ghf(h^{-1}g^{-1}p) = gf(g^{-1}p)$。因此该和是良定义的。对$x \in G$，我们有$(\operatorname{Tr}f)(xp) = \sum xg' f(g'^{-1}p)$，其中$g' = x^{-1}g$，所以$\operatorname{Tr} f$是$G$-线性的。它与$f \mapsto fd$可交换。由上同调诱导的映射是**余限制**$\operatorname{cor}\colon H^n(H, A) \to H^n(G, A)$。它在$A$中是自然的，并与连接映射可交换。@fig:grco-transfer表明$0$次的情形。

::: figure fig:grco-transfer {fig=a10-grco-transfer width=0.95}
在$G = C_6$作用下对六边形上函数的陪集求和，以及$H = \{1, s^3\}$。左图：一个具有$H$对称性的函数，因此相对顶点的值相等。中图：它在$1$、$s$、$s^2$下的三个平移。右图：它们的和，是常函数。如果原函数一开始就是常函数，那么这个和是原函数的$3$倍。
:::

::: theorem thm:grco-cor-res (限制与余限制) {lean="none: Mathlib has no corestriction on group cohomology in all degrees"}
设$H$是$G$的有限指数子群。则$\operatorname{cor} \circ \operatorname{res}\colon H^n(G, A) \to H^n(G, A)$是乘以$[G : H]$。
:::

::: proof
设$f \in \operatorname{Hom}_G(P_n, A)$。则对所有$g$，$gf(g^{-1}p) = f(p)$，因此$\operatorname{Tr}f = [G : H]f$。
:::

对于有限群$G$和$H = 1$，这又是@cor:grco-annihilate，因为$H^n(1, A) = 0$对$n \geq 1$成立。对于 Sylow 子群，结论更强。对于阿贝尔群$M$，设$M(p)$是由阶为$p$的幂的元素构成的子群。

::: corollary cor:grco-sylow (Sylow 子群) {lean="none: the statement uses corestriction on group cohomology in all degrees, which Mathlib does not have"}
设$G$有限，$n \geq 1$，并设$P$是$G$的 Sylow $p$-子群。则$H^n(G, A)$是各群$H^n(G, A)(p)$的直和，其中$p$取遍整除$\lvert G \rvert$的素数。限制到$P$在$H^n(G, A)(p)$上是单射。因此，一个类是$0$当且仅当它对每个$p$的一个 Sylow 子群的限制都是$0$。
:::

::: proof
群 $H^n(G, A)$ 被 $\lvert G \rvert$ 消去，因此它是其关于这些 $p$ 的各 $p$-部分的直和。设 $x$ 位于与 $\operatorname{res}(x) = 0$ 对应的 $p$-部分中。那么 $[G : P]x = 0$。$x$ 的阶是 $p$ 的幂，并且 $[G : P]$ 不能被 $p$ 整除。所以 $x = 0$。对于最后一个断言，令 $x = \sum x_p$。$x_q$ 在 $P$ 上的限制属于 $H^n(P, A)$，它被 $p$ 的一个幂消去，所以它是 $q \neq p$ 的 $0$。因此 $P$ 上的 $\operatorname{res}(x_p) = \operatorname{res}(x) = 0$，并且 $x_p = 0$。
:::

::: example ex:grco-sylow-split (分裂性可在一个 Sylow 子群上看出)
设$E$是有限群，设$A$是阶为$p$的幂的阿贝尔正规子群，并设$G = E/A$。设$S/A$是$G$的 Sylow$p$-子群。群$H^2(G, A)$被$p$的某次幂零化，因此它就是自身的$p$-部分。所以，$E$的类是$0$当且仅当它在$S/A$上的限制是$0$。由@thm:grco-extensions，$A$在$E$中有补群当且仅当它在$S$中有补群，且$S$是$E$的 Sylow$p$-子群。这是 Gaschütz 的定理@gaschutz1952。

例如，设$A$是群$\mathrm{SL}_2(\mathbb{F}_3)$的阶为$24$的子群$\{1, -1\}$。它的 Sylow$2$-子群是$Q_8$，在其中$A$没有补群。因此$\mathrm{SL}_2(\mathbb{F}_3)$不在$A$上分裂。
:::

::: check chk:grco-subgroups
1. 群 $C_2$ 交换 $\mathbb{Z}^2$ 的两个坐标。对所有 $n$，使用 @thm:grco-shapiro 找到 $H^n(C_2, \mathbb{Z}^2)$。
2. $\operatorname{cor}\colon H^0(H, \mathbb{Z}) \to H^0(G, \mathbb{Z})$ 对于平凡模和一个有限指数的子群 $H$ 是什么？
3. 设 $G = S_3$，设 $A$ 是定义在 $\mathbb{F}_2$ 上的向量空间。哪一个子群决定 $H^n(S_3, A)$ 中的类是否为 $0$？
:::
