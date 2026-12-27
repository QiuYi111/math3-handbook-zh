---
title: 按缩放分类的格与模群
---

两个晶格$\Lambda$和$c\Lambda$在$c \ne 0$下给出相同的理论：$z \mapsto cz$将一个环面映射到另一个环面，并把椭圆函数映为椭圆函数。本节描述这些晶格在此类缩放下的情形。答案是上半平面在莫比乌斯变换群作用下的商空间，以及该空间上的函数$j$。

## 缩放

@eq:ell-wp和@eq:ell-eisenstein的每一项以简单的方式缩放。对于$c \ne 0$，
$$ \wp(cz; c\Lambda) = c^{-2} \wp(z; \Lambda) , \qquad G_k(c\Lambda) = c^{-k} G_k(\Lambda) , \qquad g_2(c\Lambda) = c^{-4} g_2(\Lambda) , \qquad g_3(c\Lambda) = c^{-6} g_3(\Lambda) . $$ {#eq:ell-scaling}
我们称$\Lambda$和$c\Lambda$为*相似*的。每个晶格$\mathbb{Z}\omega_1 + \mathbb{Z}\omega_2$都与$\omega_1^{-1} \Lambda = \mathbb{Z} + \mathbb{Z} \tau$相似，其中$\tau = \omega_2/\omega_1$。若$\operatorname{Im} \tau < 0$，就交换$\omega_1$和$\omega_2$。因此我们可以取$\tau$位于上半平面$\mathbb{H} = \{ \tau : \operatorname{Im} \tau > 0 \}$，并记作$\Lambda_\tau = \mathbb{Z} + \mathbb{Z}\tau$。

不同的$\tau$可以给出相似的晶格，因为一个晶格有许多组基。例如$\Lambda_{\tau + 1} = \Lambda_\tau$和$\Lambda_{-1/\tau} = \tau^{-1} \Lambda_\tau$。

::: definition def:ell-modular-group (模群)
**模群**$\mathrm{SL}_2(\mathbb{Z})$是由满足$ad - bc = 1$、元素为整数的$2 \times 2$矩阵$\begin{pmatrix} a & b \\ c & d \end{pmatrix}$组成的群。它通过莫比乌斯变换（@def:conf-mobius）作用于$\mathbb{H}$。
$$ g \tau = \frac{a \tau + b}{c \tau + d} , \qquad \operatorname{Im} (g\tau) = \frac{\operatorname{Im} \tau}{|c\tau + d|^2} . $$ {#eq:ell-modular-action}
:::

::: lean def:ell-modular-group
:::

虚部的公式由$\operatorname{Im} \frac{a\tau + b}{c\tau + d} = \frac{\operatorname{Im}((a\tau + b)(c\bar\tau + d))}{|c\tau + d|^2}$和$ad - bc = 1$推导得出。因此，$g$将$\mathbb{H}$映射到自身，并且由@thm:conf-mobius-group可知，该作用保持乘积关系。矩阵$\pm I$的作用为恒等变换。两个元素具有特殊地位：
$$ T = \begin{pmatrix} 1 & 1 \\ 0 & 1 \end{pmatrix} , \quad T\tau = \tau + 1 , \qquad S = \begin{pmatrix} 0 & -1 \\ 1 & 0 \end{pmatrix} , \quad S\tau = -\frac{1}{\tau} . $$

::: proposition prop:ell-similar-lattices (相似的晶格) {lean="none: needs a change between the bases of two lattices with the sign of the determinant; the proof is long"}
对$\tau, \tau' \in \mathbb{H}$，晶格$\Lambda_\tau$和$\Lambda_{\tau'}$相似，当且仅当对某个$g \in \mathrm{SL}_2(\mathbb{Z})$有$\tau' = g\tau$。
:::

::: proof
设$\tau' = g\tau$。则$(c\tau + d) \Lambda_{\tau'} = \mathbb{Z}(a\tau + b) + \mathbb{Z}(c\tau + d)$。矩阵$g$在$\mathbb{Z}$上可逆，所以这就是$\Lambda_\tau$。

反过来，设$\Lambda_{\tau'} = \lambda \Lambda_\tau$。则$\lambda \tau$和$\lambda$是$\tau'$与$1$的整数线性组合，反之亦然。因此$\lambda\tau = a \tau' + b$，$\lambda = c\tau' + d$，其中整数矩阵在$\mathbb{Z}$上可逆，其行列式为$\pm 1$。于是$\tau = h\tau'$，其中$h = \begin{pmatrix} a & b \\ c & d \end{pmatrix}$；而@eq:ell-modular-action的计算给出$\operatorname{Im} \tau = (ad - bc) \operatorname{Im} \tau' / |c\tau' + d|^2$。两个虚部都是正的，所以$ad - bc = 1$，且$\tau' = h^{-1} \tau$。
:::

## 基本域

下一个结果在相似意义下为每个晶格选取一个代表，边界点除外。

::: proposition prop:ell-fundamental-domain (基本域)
设$F = \{ \tau \in \mathbb{H} : |\operatorname{Re} \tau| \le \frac12, \ |\tau| \ge 1 \}$。每个$\tau \in \mathbb{H}$都在$\mathrm{SL}_2(\mathbb{Z})$下等价于$F$中的点。$F$中两个不同的点，只有在位于$F$的边界上时才可能等价，此时它们通过$T^{\pm 1}$或$S$相联系。
:::

::: proof
我们证明第一个结论，其中$g$属于由$S$和$T$生成的子群$G$。固定$\tau$。对每个$y > 0$，只有有限多对整数$(c, d)$满足$|c\tau + d| \le y$，因为$\Lambda_\tau$在每个圆盘里只有有限多个点。由@eq:ell-modular-action，对$g \in G$的取值$\operatorname{Im}(g\tau) \ge \operatorname{Im}\tau$来自有限多对$(c, d)$，所以它们构成有限集。因此存在$g \in G$，使$\operatorname{Im}(g\tau)$最大。$T$的幂不改变虚部，所以可以取$\tau' = g\tau$满足$|\operatorname{Re}\tau'| \le \frac12$。若$|\tau'| < 1$，则$\operatorname{Im}(S\tau') = \operatorname{Im}\tau' / |\tau'|^2 > \operatorname{Im}\tau'$，这与$g$的选取矛盾。所以$\tau' \in F$。

第二个结论的证明：在$F$中比较$\tau$和$g\tau$的$\operatorname{Im}(g\tau)$与$\operatorname{Im}\tau$，并考察$c$的少数几种可能值[@serre1973，第七章]。
:::

::: lean prop:ell-fundamental-domain
:::

@fig:ell-fundamental-domain展示了$F$及其三个像。$F$在全体群作用下的像覆盖了$\mathbb{H}$，且无重叠（仅边界除外）。第二个命题的证明结果表明，$S$和$T$生成$\mathrm{SL}_2(\mathbb{Z})$，至多相差一个符号$\pm I$。

::: figure fig:ell-fundamental-domain {fig=n5-ell-fundamental-domain width=0.75}
模群的基本域$F$，连同它的像$T(F) = F + 1$和$T^{-1}(F) = F - 1$，以及单位圆内的像$S(F)$。标出的点是$i$，它被$S$固定；以及$\rho = e^{2\pi i/3}$，它被$ST$固定。
:::

## 模不变量 j

在缩放下不变的晶格函数，就是$\mathbb{H}$上对模群不变的函数。由@eq:ell-scaling，商$g_2^3 / (g_2^3 - 27 g_3^2)$就是这样的函数，因为两项都按$c^{-12}$缩放。

::: definition def:ell-j-invariant (模不变量 j)
晶格$\Lambda$的**j-不变量**是
$$ j(\Lambda) = 1728 \, \frac{g_2^3}{g_2^3 - 27 g_3^2} , $$ {#eq:ell-j}
我们写作$j(\tau) = j(\Lambda_\tau)$表示$\tau \in \mathbb{H}$。
:::

::: lean def:ell-j-invariant
:::

由@prop:ell-distinct-roots，分母不为$0$。所以$j(c\Lambda) = j(\Lambda)$，且由@prop:ell-similar-lattices，对$g \in \mathrm{SL}_2(\mathbb{Z})$有$j(g\tau) = j(\tau)$。函数$j$在$\mathbb{H}$上全纯。级数$G_k(\tau) = \sum (m + n\tau)^{-k}$在$\mathbb{H}$的每个紧集上一致收敛，因为$\Lambda_\tau$的高度@eq:ell-height在那里有正的下界。由@thm:cif-weierstrass，这些和是全纯的。

由对称性可得两个值。正方形晶格满足$i \Lambda_i = \Lambda_i$，所以$G_6(i) = i^{-6} G_6(i) = -G_6(i)$，且$g_3 = 0$。因此$j(i) = 1728$。对$\rho = e^{2\pi i/3}$，$\rho \Lambda_\rho = \Lambda_\rho$，所以$G_4(\rho) = \rho^{-4} G_4(\rho)$，其中$\rho^{-4} = \rho^2 \ne 1$，且$g_2 = 0$。因此$j(\rho) = 0$。

::: theorem thm:ell-uniformization (每条椭圆曲线都来自一个晶格) {lean="none: the surjectivity of the modular function j is not in Mathlib; the proof is long"}
函数$j$将$\mathbb{H}$映射到$\mathbb{C}$，且$j(\tau) = j(\tau')$当且仅当对某个$g \in \mathrm{SL}_2(\mathbb{Z})$有$\tau' = g\tau$。对所有满足$g_2^3 - 27 g_3^2 \ne 0$的$g_2, g_3 \in \mathbb{C}$，都存在一个晶格，其不变量为$g_2$和$g_3$。
:::

我们不证明$j$是满射且纤维如上所述。证明用辐角原理数出$j - w$在$F$中的零点，沿$F$在足够高处截断后的边界计数[@serre1973，第七章]。最后一个结论由第一个推出。取$\tau$使$j(\tau) = 1728 g_2^3 / (g_2^3 - 27 g_3^2)$。若$g_2 \ne 0$且$g_3 \ne 0$，由@eq:ell-scaling取$c$使$g_2(c\Lambda_\tau) = g_2$。此时$j$相等给出$g_3(c\Lambda_\tau)^2 = g_3^2$；把$c$换成$ic$会改变$g_3$的符号，但不改变$g_2$。$g_2 = 0$或$g_3 = 0$的情形类似。

所以，@def:ell-elliptic-curve中系数在$\mathbb{C}$里的椭圆曲线恰好是环面$\mathbb{C}/\Lambda$，其中两条同构当且仅当它们的$j$-不变量相同。

::: check chk:ell-modular
(a) 求$F$中与$\tau = \frac{1 + i}{2}$等价的点，并给出$j(\frac{1 + i}{2})$。(b) 不用@prop:ell-similar-lattices证明$\Lambda_{\tau + 1} = \Lambda_\tau$。(c) $F$中哪个点与$\tau = 5 + 3i$等价？
:::
