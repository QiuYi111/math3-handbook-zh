---
title: 比伯巴赫第一定理
---

**平坦黎曼流形**是具有$K = 0$的黎曼流形。如果它完备且连通，那么它形如$\mathbb{R}^n/\Gamma$，其中$\Gamma$是满足$A \in O(n)$的映射$g(x) = Ax + a$构成的群。我们称$A$为$g$的*旋转部分*，称$a = g(0)$为它的*平移部分*。平坦环面有由平移构成的群。是否存在没有任何平移的群？

如果对每个$r$，只有有限多个$g \in \Gamma$满足$|g(0)| \le r$，就称$\Gamma$是*离散*的。空间形式的覆盖变换群满足这一点，因为它的作用是自由的，轨道上的点不会聚集。但离散群可能含有有不动点的元素。商空间$\mathbb{R}^n/\Gamma$紧致，当且仅当存在一个数$d$，使得$\mathbb{R}^n$中每个点到$0$的轨道的距离都不超过$d$。以下是**比伯巴赫第一定理**。

::: theorem thm:scc-bieberbach (比伯巴赫)
设$\Gamma$是$\mathbb{R}^n$的一个离散等距变换群，其商空间紧致。则$\Gamma$中的平移构成一个有限指数的正规子群$L \cong \mathbb{Z}^n$，且$L$包含$n$个线性无关的平移。
:::

*计划：* 如果两个旋转部分都接近$1$，那么它们的交换子就更接近。交换子的交换子非常接近单位元，以至于它们就是单位元，因为群是离散的。由此可知，小的旋转部分彼此可交换，进而它们都是$1$（@fig:scc-bieberbach）。

我们使用矩阵的范数$|X| = \max_{|v| = 1} |Xv|$。若乘以一个正交矩阵，其值不变。写出$[g, h] = ghg^{-1}h^{-1}$。对于$g(x) = Ax + a$和$h(x) = Bx + b$，$[g, h]$的旋转部分是$C = [A, B]$。由$C - 1 = \big((A - 1)(B - 1) - (B - 1)(A - 1)\big)A^{-1}B^{-1}$可得
$$ |C - 1| \le 2\,|A - 1|\,|B - 1| . $$ {#eq:scc-commutator}
平移部分$c$满足$C(Ba + b) + c = Ab + a$，因为$[g, h]hg = gh$。所以
$$ c = (A - 1)b - (B - 1)a - (C - 1)(Ba + b) . $$ {#eq:scc-commutator-shift}

::: lemma lem:scc-frobenius (与交换子可交换)
设$A, B \in O(n)$，设$A$与$[A, B]$可交换，且设$|B - 1| < \sqrt{2}$。则$AB = BA$。
:::

::: proof
$[A, B] = A \cdot BA^{-1}B^{-1}$，所以$A$与$A' = BAB^{-1}$可交换。设$V_\lambda \subseteq \mathbb{C}^n$为$A$的特征子空间。它们彼此正交，且$BV_\lambda$是$A'$的特征子空间。由于$A$与$A'$可交换，它把$BV_\lambda$映到自身，所以$BV_\lambda$是空间$BV_\lambda \cap V_\mu$的直和。假设$BV_\lambda \cap V_\mu \ne 0$且$\mu \ne \lambda$。那么存在单位向量$v \in V_\lambda$满足$Bv \in V_\mu$。于是$v \perp Bv$且$|Bv - v| = \sqrt{2}$，矛盾。所以对每个$\lambda$都有$BV_\lambda = V_\lambda$，且$B$与$A$可交换。
:::

::: proof (@thm:scc-bieberbach的证明)
*第一步。如果$g, h \in \Gamma$满足$|A - 1| < \frac14$和$|B - 1| < \frac14$，则$AB = BA$。* 设$h_0 = h$和$h_{i+1} = [g, h_i]$，其部分分别为$B_i$和$b_i$。由@eq:scc-commutator得$|B_{i+1} - 1| \le \frac12|B_i - 1|$，所以$|B_i - 1| \le 2^{-i-2}$。由@eq:scc-commutator-shift
$$ |b_{i+1}| \le \tfrac14|b_i| + |B_i - 1|\,|a| + |B_{i+1} - 1|\,(|a| + |b_i|) \le \tfrac12|b_i| + 2^{-i-1}|a| . $$
所以 $b_i \to 0$。由于 $\Gamma$是离散的，$h_i$只有有限多个不同的元素。它们收敛于单位元，因此 $h_i = 1$对某个 $i$成立，且 $B_i = 1$。若 $B_{i+1} = 1$与 $i \ge 1$，则 $A$与 $B_i = [A, B_{i-1}]$可交换。由 @lem:scc-frobenius知它也与 $B_{i-1}$可交换，故 $B_i = 1$。我们降维至 $B_1 = [A, B] = 1$。

*第二步。设$u$为单位向量，$\varepsilon > 0$且$r > 0$。存在$h \in \Gamma$满足$|B - 1| < \varepsilon$、$|b| > r$和$\big|\frac{b}{|b|} - u\big| < \varepsilon$。* 对每个整数$j \ge 1$，存在$h_j \in \Gamma$满足$|h_j(0) - ju| \le d$。群$O(n)$是紧致的，所以可取子列使旋转部分$B_j$收敛。选定其中足够大的$i$，使$|B_jB_i^{-1} - 1| < \varepsilon$对所有后续的$j$成立。元素$h = h_jh_i^{-1}$的平移部分为$b_j - B_jB_i^{-1}b_i$。它到$ju$的距离至多为$d + |b_i|$。所以$j$很大时，它是长的，而且方向几乎为$u$。

*第3步。若$g \in \Gamma$满足$|A - 1| < \frac14$，则$A = 1$。* 假设$A \ne 1$。令$W$为$A - 1$的核的正交补。由于$A$正交，它把$W$映到自身，且$A - 1$在$W$上可逆。因此存在一个$\sigma > 0$，使$|(A - 1)^2w| \ge \sigma|w|$对所有$w \in W$成立。取单位向量$w \in W$，以及步骤2中的$h$，满足$u = w$、$\varepsilon < \frac14$和$\varepsilon < \sigma$。由步骤1，$C = [A, B] = 1$，所以$[g, h]$是平移$c = (A - 1)b - (B - 1)a$。若$\Gamma$包含平移$x$，则它与$g$的交换子是平移$(A - 1)x$。因此$\Gamma$包含一切平移$(A - 1)^kc$，其中$k$取遍所有值。这些平移趋于$0$，所以对某个$k$有$(A - 1)^kc = 0$。矩阵$A - 1$在$W$上可逆，在$W^\perp$上为零，所以$(A - 1)c = 0$。也就是说，
$$ (A - 1)^2b = (A - 1)(B - 1)a . $$
右边的长度至多为$\frac{1}{16}|a|$。左边为$b = |b|(w + e)$，其中$|e| < \varepsilon$，所以长度至少为$|b|(\sigma - \frac{\varepsilon}{16}) \ge \frac{\sigma}{2}|b|$。这是矛盾，因为$|b|$可以任意大。

*第4步。平移生成$\mathbb{R}^n$。* 对$\varepsilon < \frac14$使用第2步。由第3步，元素$h$是平移，其方向可以任意接近$u$。当$u$接近一个规范正交基的$n$个向量时，我们得到$n$个线性无关的平移$t_1, \dots, t_n$。$\Gamma$中所有平移构成的群$L$是$g \mapsto A$的核，所以是正规的。作为$\mathbb{R}^n$的离散子群，它在由$t_i$张成的胞中只有有限多个元素，所以$\mathbb{Z}t_1 + \dots + \mathbb{Z}t_n$在$L$中的指数$m$有限。因此$L$夹在这个群与它的$\frac{1}{m}$倍之间，并且$L \cong \mathbb{Z}^n$。

*第5步。指数有限。* 若$g, g' \in \Gamma$中两个旋转部分$A$、$A'$满足$|A' - A| < \frac14$，则$|A'A^{-1} - 1| < \frac14$。由第3步，$A' = A$。所以不同的旋转部分之间的距离至少为$\frac14$。紧集$O(n)$中这样的矩阵只有有限多个。它们构成的群同构于$\Gamma/L$。
:::

旋转部分构成的群$\Gamma/L$是平直流形$\mathbb{R}^n/\Gamma$的和乐群：沿同一点处的闭路作平行移动，就得到这些矩阵。

::: figure fig:scc-bieberbach {fig=g8-scc-bieberbach width=1.0}
(a) 对$\mathbb{R}^3$中绕正交轴各旋转$14°$的两个旋转，应用第1步。圆点是按对数尺度画出的$|B_i - 1|$。直线是证明中的界$2^{-i-2}$。(b) 平面$W$中的第3步，其中旋转$A$的角度为$14°$。向量$(A - 1)^kc$属于$\Gamma$的平移。它们趋于$0$，这在离散群中是不可能的。从一支箭头到下一支箭头，尺度增大$4$倍。
:::

::: corollary cor:scc-flat-cover (一个环面作为覆叠)
设$M$是一个紧致连通的平坦黎曼流形。则存在一个平坦紧致流形$T$和一个有限群$G$，该群在$T$上自由地作用于等距变换，且$M$与$T/G$等距。特别地，$T \to M$是具有有限片数的正规覆盖。
:::

::: proof
由@thm:scc-killing-hopf得$M = \mathbb{R}^n/\Gamma$，且$\Gamma$是离散的，商空间紧致。取@thm:scc-bieberbach中的$L$，令$T = \mathbb{R}^n/L$和$G = \Gamma/L$。由于$L$正规，$G$作用在$T$上，且$T/G = \mathbb{R}^n/\Gamma$。设$gL$固定$x$中的一点。则$g(x) = x + t$，其中$t \in L$，所以$t^{-1}g$固定$x$。由于$\Gamma$作用自由，$g = t \in L$。
:::

贝尔伯赫的另两个定理在此不加证明地引用@bieberbach1912。*第二*个定理说，在每一维中，若同构的群只计一次，则只有有限多个具有紧致商空间的离散群。*第三*个定理说，这样的两个群之间的同构必形如$g \mapsto \psi g\psi^{-1}$，其中仿射映射$\psi(x) = Px + s$的矩阵$P$可逆。所以每一维中，在仿射映射意义下，只有有限多个紧致平坦流形。度量并不唯一确定，平坦环面就是例子。

::: check chk:scc-bieberbach
1. $\mathbb{R}^3$的螺旋转动群〔由$x \mapsto Ax + e_3$生成，其中旋转$A$绕$e_3$的轴转过角$\theta$，而该角不是$\pi$的有理倍数〕除了$1$以外不含平移。@thm:scc-bieberbach的哪个假设不成立？
2. 证明在哪些地方用到了$\Gamma$是离散的？请给出两处。
3. @ex:chad-flat-manifolds中克莱因瓶的$L$是什么？它的指数是多少？
:::
