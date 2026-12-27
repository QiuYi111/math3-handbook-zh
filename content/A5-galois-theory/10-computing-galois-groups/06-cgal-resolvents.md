---
title: 预解式
---

判别式的平方根和预解三次式是同一个想法的两种情形。取一个根的表达式，看群是否保持它不变。本节一般地陈述这一想法，并把它用于五次方程。

对$F \in K[x_1, \dots, x_n]$和$\tau \in S_n$，记$\tau F$为多项式$F(x_{\tau(1)}, \dots, x_{\tau(n)})$。$F$的稳定子是在$\tau$中满足$\tau F = F$的子群$H$。若$\tau' = \tau h$满足$h \in H$，则$\tau' F = \tau F$，所以$\tau F$只依赖于陪集$\tau H$。

::: definition def:cgal-resolvent (预解多项式)
设$f \in K[x]$关于$n$可分，根为$\alpha_1, \dots, \alpha_n$。设$F \in K[x_1, \dots, x_n]$在$S_n$中的稳定子为$H$，设$\tau_1H, \dots, \tau_mH$为$H$的陪集。$f$关于$F$的**预解多项式**为
$$ R_F(y) = \prod_{k=1}^m \big(y - (\tau_kF)(\alpha_1, \dots, \alpha_n)\big) , $$
次数为$m = [S_n : H]$。
:::

::: lean def:cgal-resolvent
:::

任何$\sigma \in S_n$都通过左乘置换陪集$\tau_kH$。因此$R_F$的系数是$\alpha_i$的对称多项式；由@cor:splf-symmetric-roots可知，它们属于$K$。对$F = \delta = \prod_{i<j}(x_i - x_j)$，稳定子为$A_n$，各陪集给出$\pm\delta$，于是$R_F = y^2 - \delta^2$，这正是一元$f$的$y^2 - \Delta$。对$F = x_1x_2 + x_3x_4$，稳定子为@sec:cgal-quartics的$D_4$，而$R_F$就是预解三次式。

::: proposition prop:cgal-resolvent-root (预解式的有理根说明了什么) {lean="none: the statement needs the action of the group of f on the roots in a fixed order, and the proof is left to a later pass"}
在@def:cgal-resolvent中，设$G \leq S_n$为$f$的群，其作用为$\sigma(\alpha_i) = \alpha_{\sigma(i)}$。

1. 若对某个$\tau \in S_n$有$G \subseteq \tau H\tau^{-1}$，则$(\tau F)(\alpha)$是$R_F$在$K$中的根。
2. 若$R_F$在$K$中有一个单根$(\tau F)(\alpha)$，则$G \subseteq \tau H\tau^{-1}$。
:::

::: proof
对$\sigma \in G$，把$\sigma$作用于$(\tau F)(\alpha) = F(\alpha_{\tau(1)}, \dots, \alpha_{\tau(n)})$，得到$F(\alpha_{\sigma\tau(1)}, \dots, \alpha_{\sigma\tau(n)}) = (\sigma\tau F)(\alpha)$。

1. 若$\sigma = \tau h\tau^{-1}$式中的元素满足$h \in H$，则$\sigma\tau = \tau h$落在$\tau H$中，且$\sigma$固定$(\tau F)(\alpha)$。因此$G$也固定它，由@thm:ftgt-galois-equiv可知它落在$K$中。
2. 设 $c = (\tau F)(\alpha) \in K$。每一个 $\sigma \in G$固定 $c$，因此 $(\sigma\tau F)(\alpha) = c$。这是属于陪集 $\sigma\tau H$的 $R_F$的根。由于 $c$是基本根，仅有一个陪集对应它，所以 $\sigma\tau H = \tau H$且 $\tau^{-1}\sigma\tau \in H$。
:::

第二部分需要一个简单根。如果$R_F$有重根，则改变根：将$\beta_i = T(\alpha_i)$设为某个$T \in K[x]$，使得$\beta_i$互不相同。然后$\sigma(\beta_i) = \beta_{\sigma(i)}$对$\sigma \in G$成立，因此该命题也适用于$\beta_i$。实际操作中，任取一个$T$，会使新的解析式可分离。

## 五次方程与阶为20的群

以$\mathbb{Z}/5$标记五次方程的根，记为$\alpha_0, \dots, \alpha_4$。第八章研究了映射$k \mapsto ak + b$作用于$\mathbb{Z}/5$在$a \neq 0$下的对称群$F_{20}$，即$x^5 - 2$群（@prop:kumm-x5-minus-2）。该群是可解群：平移$k \mapsto k + b$构成一个正规子群$C_5$，商群为$(\mathbb{Z}/5)^\times \cong C_4$。其子群$D_5$由映射$k \mapsto \pm k + b$构成，阶为10。

::: proposition prop:cgal-quintic-f20 (五次可解的传递群) {lean="none: the statement needs the transitive subgroups of S_5 and Galois's criterion in both directions, which are not in Mathlib"}
兰兰所考虑的$S_5$的真子群，除了$A_5$和$S_5$之外，都包含于某个$F_{20}$的共轭中。特别地，一个特征为0的域上的不可约五次多项式，当且仅当其 Galois 群包含于某个$F_{20}$的共轭中时，可以用根式求解。
:::

::: proof
设$G$是可迁的。则5整除$\lvert G\rvert$，所以$G$包含一个阶为5的子群$P$，由一个5循环生成。假设首先$P$在$G$中是正规的。重新编号根，使得$P$由$k \mapsto k + 1$生成。对于$\sigma \in G$，$\sigma(k + 1) = \sigma(k) + a$对某个$a \neq 0$成立，因为$\sigma P\sigma^{-1} = P$。所以$\sigma(k) = ak + \sigma(0)$，且$\sigma \in F_{20}$。

现在假设 $P$ 不是正规的。$G$ 的 Sylow 5-子群的个数整除 $\lvert G\rvert / 5$,而后者整除 $24$,且该个数为 $1 \bmod 5$ (@thm:syl-third)。因此它为 6,并且 $6 \cdot 5$ 整除 $\lvert G\rvert$。于是 $\lvert G\rvert$ 为 30、60 或 120。$S_5$ 中指数为 2 的子群是 $A_5$ (@cor:alt-normal-sn),而整个群是 $S_5$。$G$ 的一个阶为 30 的子群将有 4 个陪集,而 $S_5$ 作用在这些陪集上将给出到 $S_4$ 的同态。其核位于 $G$ 中且阶至少为 $120/24 = 5$,所以它是 $S_5$ 的一个异于 $1$、$A_5$ 和 $S_5$ 的正规子群,与 @cor:alt-normal-sn 矛盾。对 3 个陪集和 $S_3$ 作同样的论证表明 $S_5$ 没有阶为 40 的子群。

对于最后一个结论：$A_5$是单群且非常非阿贝尔（@thm:alt-a5-simple），所以$A_5$和$S_5$不可解。可解群$F_{20}$的子群都是可解的。伽罗瓦准则（@thm:kumm-criterion）完成了证明。
:::

一个解析函数可以检测$F_{20}$。设
$$ s_1 = \sum_{k \in \mathbb{Z}/5} x_kx_{k+1}, \qquad s_2 = \sum_{k \in \mathbb{Z}/5} x_kx_{k+2}, \qquad F = (s_1 - s_2)^2 . $$
一张映射 $k \mapsto ak + b$带 $a = \pm 1$保持距离为1的配对不变，因此固定了 $s_1$和 $s_2$。借助 $a = \pm 2$可交换距离1与距离2，因此交换了 $s_1$和 $s_2$。所以 $F_{20}$固定了 $F$。$F$的稳定子群则是 $F_{20}$或 $S_5$，因为其间没有严格介于两者之间的子群。这样的子群阶数为40或60，上述证明排除了40，而唯一阶数为60的子群是 $A_5$，它不包含4循环 $k \mapsto 2k$。且 $F$不具备对称性：它在 $(1, 2, 3, 0, 0)$处是 $25$，在 $(1, 0, 3, 2, 0)$处是 $1$。因此稳定子群是 $F_{20}$，且 $R_F$的次数为6。

::: proposition prop:cgal-sextic-resolvent (六次判别式是五次方程的辅助多项式。) {lean="none: the statement rests on the transitive subgroups of S_5 and on Galois's criterion in both directions, which are not in Mathlib"}
设 $f \in K[x]$ 是一个特征为 0 的域上的不可约五次多项式，设 $R_F$ 是上述 $F$ 的结式，即 *六次结式*。若 $f$ 可由根式求解，则 $R_F$ 在 $K$ 中有根。若 $R_F$ 在 $K$ 中有单根，则 $f$ 可由根式求解。
:::

::: proof
将@prop:cgal-quintic-f20与@prop:cgal-resolvent-root的两部分结合，得到$H = F_{20}$。
:::

::: example ex:cgal-sextic-four (五个五次方程)
$R_F$的系数是整数，因为$F$的系数是整数，且$f$在$\mathbb{Z}[x]$中是首一多项式。表格从根计算到80位，并进行四舍五入。

| $f$ | $\Delta(f)$ | $R_F$ | 组群 |
| --- | --- | --- | --- |
| $x^5 - 2$ | $2^4 \cdot 5^5$ | $y(y^5 - 51200000)$ | $F_{20}$ |
| $x^5 - 5x + 12$ | $8000^2$ | $(y - 100)\,g(y)$ | $D_5$ |
| $x^5 + x^4 - 4x^3 - 3x^2 + 3x + 1$ | $121^2$ | $y\,h(y)$ | $C_5$ |
| $x^5 - 4x + 2$ | $-2^4 \cdot 13259$ | 不可约 | $S_5$ |

这里$g$和$h$是不含根$100$和$0$的五次方程。对于$x^5 - 4x + 2$，
$$ R_F = y^6 + 160y^5 + 14080y^4 + 573440y^3 + 11468800y^2 + 59949056y + 419430400 , $$
没有有理根，因此$x^5 - 4x + 2$不能用根式求解。
:::

在中间行中，判别式是完全平方数，所以$G$属于$F_{20} \cap A_5$的一个共轭。该群是二面体群$D_5$。它的传递子群是$D_5$和$C_5$。对于$x^5 - 5x + 12$，模3的模式是$1\,2\,2$，因此$G$包含一个阶为2的元素，且$G = D_5$。最后一个五次方程的根是$2\cos(2\pi/11)$，其分裂域是$\mathbb{Q}(\zeta_{11})$的实子域，次数为5。因此其群是$C_5$，其模式仅是$1^5$和$5$。

该方法可推广。斯坦杜哈尔方法沿$S_n$的传递子群格点下行。在每一步中，它为一个最大子群计算一个根式，并检验该根式是否存在，且已知$f$的根具有高精度。计算机代数系统采用该方法的改进版本，结合德迪金定理。

::: check chk:cgal-resolvents
1. $S_4$的哪一个子群是$F = x_1 + x_2$的稳定子群？$R_F$的次数是多少？
2. 第一部分的$R_F$在$f$是不可约四次多项式时，能否有简单的有理根？
3. 为什么$F_{20} \cap A_5$等于$D_5$？
:::
