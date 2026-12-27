---
title: 最小多项式
---

$V$上的全体算子构成向量空间$\operatorname{End}(V)$，维数为$n^2$：在选定的基下，它们就是$n \times n$矩阵。所以$n^2 + 1$个算子$I, T, T^2, \dots, T^{n^2}$线性相关。也就是说，存在关系$a_0 I + a_1 T + \dots + a_{n^2} T^{n^2} = 0$，其中某个$a_i \neq 0$，这等价于存在非零多项式$p$使$p(T) = 0$。我们称$p$消去$T$。

::: lemma lem:minp-killing (消去T的多项式)
设$m$是消去$T$的非零多项式中次数最低的首一多项式。那么，多项式$p$消去$T$，当且仅当$m$整除$p$。特别地，$m$是唯一的。
:::

::: proof
若$p = qm$，则$p(T) = q(T) m(T) = 0$。反过来，设$p(T) = 0$，做带余除法，得$p = qm + r$，其中$\deg r < \deg m$。于是$r(T) = p(T) - q(T) m(T) = 0$，所以$r$消去$T$。按$m$的选法，有$r = 0$。如果$m'$是另一个同样次数、也消去$T$的首一多项式，那么$m \mid m'$；而两个次数相同、满足$m \mid m'$的首一多项式必定相等。
:::

::: lean lem:minp-killing
:::

::: definition def:minp-minimal-polynomial (最小多项式)
**最小多项式**$m_T$是消去$T$的、次数最低的首一多项式，即满足$m_T(T) = 0$。方阵$A$的最小多项式$m_A$也这样定义。
:::

::: lean def:minp-minimal-polynomial
:::

相似矩阵具有相同的最小多项式，因为 $p(S^{-1} A S) = S^{-1} p(A) S$。所以 $m_T$是矩阵 $T$在任意基下的最小多项式。$m_T$的次数至少为 $1$，因为 $V \neq \{0\}$，因此 $I \neq 0$。

::: theorem thm:minp-minimal-polynomial (最小多项式)
设$T$是数域$F$上有限维空间$V \neq \{0\}$上的算子。

1. 最小多项式$m_T$存在，并且多项式$p$消去$T$，当且仅当$m_T \mid p$。
2. 数域$F$中的数$\lambda$是$T$的特征值，当且仅当$m_T(\lambda) = 0$。
:::

::: proof
第1部分就是上面的维数计数，只是用上了@lem:minp-killing。对第2部分，设$Tv = \lambda v$，其中$v \neq 0$。由@prop:minp-eigen-poly得$0 = m_T(T) v = m_T(\lambda) v$，所以$m_T(\lambda) = 0$。反过来，设$m_T(\lambda) = 0$。由因式定理，$m_T = (x - \lambda) q$，其中$\deg q < \deg m_T$。那么$q(T) \neq 0$；按$m_T$的选法，这说明$w = q(T) v \neq 0$，其中$v$。又因为$(T - \lambda I) w = m_T(T) v = 0$，所以$w$是特征向量，对应特征值$\lambda$。
:::

::: lean thm:minp-minimal-polynomial
:::

该定理给出了特征值，而无需计算行列式。特征多项式也以特征值为根，第5.4节说明$m_T$能整除它。两者在因式的指数上可能不同。

::: example ex:minp-small (小矩阵的最小多项式)
1. $m_I = x - 1$和$m_0 = x$。更一般地$m_{cI} = x - c$，标量矩阵是其最小多项式次数为$1$的矩阵。
2. $D = \operatorname{diag}(2, 2, 3)$有$m_D = (x - 2)(x - 3)$。这个乘积杀死了$D$，因为它在每个$e_i$上是$0$。没有次数为$1$的因子能杀死$D$，因为$D$不是标量。它的特征多项式是$(x - 2)^2 (x - 3)$。
3. $A = \begin{bmatrix} 2 & 1 & 0 \\ 0 & 2 & 0 \\ 0 & 0 & 3 \end{bmatrix}$与$D$具有相同的特征多项式，但$(A - 2I)(A - 3I) e_2 = (A - 3I) e_1 = -e_1 \neq 0$。因此$m_A = (x - 2)^2 (x - 3)$。这再次证明了$A$和$D$不相似。
4. $\mathbb{R}^2$上的旋转$R$转直角，满足$R^2 = -I$。没有次数为$1$的多项式能消去$R$，所以$m_R = x^2 + 1$。它没有实根，因而$R$没有实特征值。
5. @ex:minp-nilpotent-shift上的移位算子$N$满足$m_N = x^n$：因为$x^n$消去$N$，而它的首一因式只有$x^k$。
:::

::: definition def:minp-nilpotent (幂零算子)
一个算子$N$是**幂零算子**，当且仅当$N^k = 0$对某个$k \geq 1$成立。
:::

::: lean def:minp-nilpotent
:::

若$N^k = 0$，则$m_N$整除$x^k$，所以$m_N = x^j$，其中$j \leq k$。由@thm:minp-minimal-polynomial的第2部分可知，$N$的特征值只有$0$。下一节将证明$j \leq n$，因此对维数为$n$的空间上每个幂零算子$N$，都有$N^n = 0$。@ex:minp-nilpotent-shift和它的求导算子都是幂零的，且满足$j = n$。

$D = \operatorname{diag}(2, 2, 3)$与$A$的可能最小多项式是$(x - 2)^2 (x - 3)$的首一因式，这些因式都含有根$2$和$3$（@fig:minp-divisor-lattice）。第5.4节解释了为何$m_T$总是$\chi_T$的因式之一。

::: figure fig:minp-divisor-lattice {fig=a2-minp-divisor-lattice width=0.7}
$(x - 2)^2 (x - 3)$的六个首一因式，每个都与其上方只多一个因子的因式相连。消去$D = \operatorname{diag}(2, 2, 3)$的因式是$m_D = (x - 2)(x - 3)$的倍数，用圆圈标出。每一个可能的最小多项式都必须同时有根$2$和$3$。
:::

## Krylov 序列

矩阵很大时，在维数为$n^2$的空间里逐个考察幂$I, A, A^2, \dots$，速度很慢。其实只要一个向量，在维数为$n$的空间里就能完成。取$V$中的一个向量$v$，下面这些向量
$$ v, \; Tv, \; T^2 v, \; T^3 v, \; \dots $$
构成$v$的[Krylov 序列]{.idx}。设$d$是使得$T^d v$落入$v, \dots, T^{d-1} v$的张成空间中的第一个下标。第 4 章证明了，这个张成空间是包含$v$的最小不变子空间（@prop:inv-smallest-invariant）。线性关系$T^d v = c_0 v + c_1 Tv + \dots + c_{d-1} T^{d-1} v$给出一个首一多项式
$$ m_{T,v}(x) = x^d - c_{d-1} x^{d-1} - \dots - c_1 x - c_0 $$
满足$m_{T,v}(T) v = 0$。@lem:minp-killing的论证中，把整个$V$换成$v$，可以说明：对任何满足$p(T)v = 0$的多项式$p$，$m_{T,v}$都整除它。我们把$m_{T,v}$称为向量$v$的最小多项式。由于$m_T(T) v = 0$，$m_{T,v}$整除$m_T$。@fig:minp-krylov画出了$\mathbb{R}^3$中的一个 Krylov 序列。

::: figure fig:minp-krylov {fig=a2-minp-krylov width=0.6}
$v = (1, 1, 0)$关于$A = \begin{bmatrix} 2 & 1 & 0 \\ 0 & 2 & 0 \\ 0 & 0 & 3 \end{bmatrix}$的 Krylov 序列。向量$v$、$Av = (3, 2, 0)$和$A^2 v = (8, 4, 0)$都在平面$z = 0$内，且$A^2 v = 4Av - 4v$。因此$m_{A,v} = (x - 2)^2$。
:::

::: proposition prop:minp-lcm (由向量导出的最小多项式) {lean="none: Mathlib has the minimal polynomial and the least common multiple, but not the minimal polynomial as the least common multiple of the local minimal polynomials of a basis"}
如果$v_1, \dots, v_n$是$V$的一个基，则$m_T$是$m_{T,v_1}, \dots, m_{T,v_n}$的最小公倍式：每个多项式都整除的次数最少的首一多项式。
:::

::: proof
设$L$为最小公倍数。每个$m_{T,v_i}$整除$m_T$，所以$L \mid m_T$。反之，对每个$i$都有$L(T) v_i = 0$，因为$m_{T, v_i} \mid L$。一个在基上为零的算子也为零，所以$L(T) = 0$和$m_T \mid L$。两者均为首一多项式，所以$L = m_T$。
:::

这个算法把序列中的每个新向量对前面的向量做约化，就像行化简那样。每得到一个约化后的向量，同时保留从$v$出发生成它的多项式。第一个约化为$0$的向量给出线性关系，相应的多项式就是$m_{T,v}$。程序包`examples/A2/minpoly`在$\mathbb{Q}$上运行它。只要把步骤中的变换换成在矩阵空间里乘以$A$，同样的代码就会依次计算$I, A, A^2, \dots$，并直接返回$m_A$。

::: algorithm alg:minp-krylov (向量的最小多项式)
1. 令$w = v$，并从一个空列表开始，列表中的每一项是一对（约化后的向量，多项式）
2. 对$d = 0, 1, 2, \dots$依次进行以下操作
3. | 用列表中已有的项约化$w$，同时用列表中多项式相应的倍数把$x^d$一起约化，得到$r$和$p$
4. | 若 $r = 0$，返回 $p$ 除以它的首项系数
5. | 把数对$(r, p)$加入列表，并把$w$换成$Tw$
:::

```go file=examples/A2/minpoly/minpoly.go region=krylov
w := v
for d := 0; ; d++ {
    xd := make([]int64, d+1)
    xd[d] = 1 // w = T^d v comes from the polynomial x^d
    r, p := e.reduce(append([]*big.Rat(nil), w...), poly.New(xd...))
    piv := -1
    for j := range r {
        if r[j].Sign() != 0 {
            piv = j
            break
        }
    }
    if piv < 0 { // T^d v depends on the earlier vectors: p(T) v = 0
        return poly.Monic(p)
    }
    e.vecs, e.polys, e.pivot = append(e.vecs, r), append(e.polys, p), append(e.pivot, piv)
    w = step(w)
}
```

::: example ex:minp-krylov (手工求解Krylov序列)
取@ex:minp-small中的$A$，也就是第3部分。对$e_1$：$Ae_1 = 2e_1$，所以$m_{A,e_1} = x - 2$。对$e_2$：$Ae_2 = (1, 2, 0)$与$e_2$线性无关，又$A^2 e_2 = (4, 4, 0) = 4 Ae_2 - 4 e_2$，所以$m_{A, e_2} = x^2 - 4x + 4 = (x - 2)^2$。对$e_3$：$m_{A, e_3} = x - 3$。最小公倍式是$(x - 2)^2 (x - 3)$，与前面得到的一致。
:::

::: check chk:minp-minimal-polynomial
求投影$P = \begin{bmatrix} 1 & -2 \\ 0 & 0 \end{bmatrix}$及矩阵$\operatorname{diag}(1, -1, 1)$的最小多项式。
:::
