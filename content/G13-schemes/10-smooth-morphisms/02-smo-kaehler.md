---
title: 代数的微分
---

## 导子与普遍导子

设$A \to B$是环同态，$M$是一个$B$-模。一个*$A$-导子*$D : B \to M$是加法映射，对所有$b, b' \in B$满足$D(bb') = b\,D(b') + b'D(b)$，并且对$A$中元素的像$a$满足$D(a) = 0$。乘积法则表明$D$是$A$-线性的。$A$-导子构成一个$B$-模$\operatorname{Der}_A(B, M)$。我们希望找到一个导子，所有其他导子都由它得出。

::: definition def:smo-kaehler (微分)
设$A \to B$为环同态。**Kähler 微分模**$\Omega_{B/A}$是$B$-模，对每个$b \in B$有一个生成元$db$，并满足如下关系：
$$ d(b + b') = db + db', \qquad d(bb') = b\,db' + b'\,db, \qquad da = 0 $$ {#eq:smo-relations}
对于$b, b' \in B$以及$A$中元素的所有像$a$，都有上述关系。映射$d : B \to \Omega_{B/A}$是一个$A$-导子。
:::

::: lean def:smo-kaehler
:::

在$\Omega_{B/A}$上的线性映射就是为$db$选取值并满足这些关系。因此，对每个$B$-模$M$，都有一个双射
$$ \operatorname{Hom}_B(\Omega_{B/A}, M) \to \operatorname{Der}_A(B, M), \qquad h \mapsto h \circ d . $$ {#eq:smo-universal}
每个导子都唯一地经过$d$（@fig:smo-kaehler）。对于函数域为$K$的曲线，G7 有另一定义：微分是$K$的导子上的线性形式（G7，@def:cdiv-differential）。在$M = K$的情况下由@eq:smo-universal可知，导子构成$\Omega_{K/k}$的对偶空间。这个空间维数有限，所以等于它的二次对偶。因此两种概念一致，$df$也相同。

::: figure fig:smo-kaehler {fig=g13-smo-kaehler width=0.75}
从$B$到模$M$的导子$D$经过普遍导子$d$。线性映射$h$把$db$映到$D(b)$，并且它是唯一这样做的映射。
:::

::: proposition prop:smo-jacobian (由方程求微分) {lean="none: this library has not stated the Jacobian criterion for the quotient by the relations yet"}
设$P = A[x_i : i \in I]$是任意变量集合上的多项式环，且设$B = P/(f_j : j \in J)$。则$\Omega_{P/A}$是自由模，基为$(dx_i)_{i \in I}$。$B$-模$\Omega_{B/A}$由$dx_i$生成，关系为
$$ \sum_i \frac{\partial f_j}{\partial x_i}\,dx_i = 0 \qquad (j \in J) . $$ {#eq:smo-jacobian}
所以对于有限多个变量和方程，$\Omega_{B/A}$是*雅可比矩阵*$(\partial f_j/\partial x_i)$的余核，每一列对应一个方程。
:::

::: proof
设$N$是$B$-模，由生成元$e_i$和关系$\sum_i (\partial f_j/\partial x_i)e_i = 0$定义。映射$D : P \to N$，$f \mapsto \sum_i (\partial f/\partial x_i)e_i$，是一个$A$-导子。它满足$D(gf_j) = g\,D(f_j) + f_jD(g) = 0$，因为$f_j = 0$在$B$中为零，且$D(f_j) = 0$由$N$的关系得到。因此它给出一个$A$-导子$D : B \to N$，满足$D(x_i) = e_i$。由@eq:smo-universal存在线性映射$h : \Omega_{B/A} \to N$，满足$h(dx_i) = e_i$。

在另一个方向，把$e_i$映到$dx_i$。它保持关系，因为由规则@eq:smo-relations在$\Omega_{B/A}$中得到$\sum_i (\partial f_j/\partial x_i)dx_i = d(f_j(x)) = 0$。两个映射互为逆映射，因为$dx_i$生成$\Omega_{B/A}$。对于$J = \varnothing$，我们得到关于$P$的结论。
:::

每一个$A$-代数都有这样的表示，因此该命题计算了所有微分模。

::: example ex:smo-node-cusp (节点与尖点)
设$k$为一个域。对于节点$B = k[x, y]/(xy)$，模$\Omega_{B/k}$的生成元为$dx$、$dy$，关系为$y\,dx + x\,dy = 0$。对于尖点$B = k[x, y]/(y^2 - x^3)$，关系为$2y\,dy = 3x^2dx$。在两种情况下，矩阵在原点处是$0$。因此，$\Omega_{B/k}$的纤维在原点处的维数为$2$，依据@eq:qcoh-rank-matrix。

在节点的每个其他点上，$x$或$y$不等于$0$，且维数为$1$。在尖点的另一个点上，$x$和$y$都不同于$0$。在每个特征下，$2$或$3$是一个单位，因此维数又是$1$（@fig:smo-cusp）。
:::

::: figure fig:smo-cusp {fig=g13-smo-cusp width=0.75}
尖点处微分纤维的维数$y^2 = x^3$。它在光滑点处为$1$，在原点处为$2$。右图显示它在点$(t^2, t^3)$的参数$t$上的情形。
:::

::: example ex:smo-gaussian (高斯整数)
对于$\mathbb{Z}$上的$\mathbb{Z}[i] = \mathbb{Z}[x]/(x^2 + 1)$，我们有一个生成元$di$和关系$2i\,di = 0$。由于$i$是单位，有$\Omega_{\mathbb{Z}[i]/\mathbb{Z}} \cong \mathbb{Z}[i]/(2)$。它有四个元素，其支撑是$(1 + i)$在$2$上的像。这是$x^2 + 1$在该素点处有重根的那个素点。
:::

## 对角线的理想

还有第二种构造，它适用于概形。两个$B$给出$\operatorname{Spec} B \times_{\operatorname{Spec} A}\operatorname{Spec} B$上的函数$b \otimes 1$和$1 \otimes b$。它们的差是从第一点到第二点的$b$的变化。微分$db$是这个变化的二阶近似。

::: proposition prop:smo-diagonal (从对角线出发的微分)
设$I$为乘法$B \otimes_A B \to B$的核。则$I/I^2$是$B$-模，且
$$ \Omega_{B/A} \to I/I^2, \qquad db \mapsto 1 \otimes b - b \otimes 1 $$ {#eq:smo-diagonal}
是一个同构。
:::

::: proof
令$\delta(b) = 1 \otimes b - b \otimes 1 \in I$。模$I/I^2$是$(B \otimes_A B)/I = B$上的模。因此$b \otimes 1$和$1 \otimes b$在它上面的作用相同，都等于$b$的作用。公式
$$ \delta(bb') = (1 \otimes b)\,\delta(b') + (b' \otimes 1)\,\delta(b) $$
表明$\delta : B \to I/I^2$是一个$A$-导数。它给出线性映射@eq:smo-diagonal。若$\sum b_i \otimes c_i \in I$，则$\sum b_ic_i = 0$，因此该元素是$\sum (b_i \otimes 1)\,\delta(c_i)$。所以这个映射是满射。

对于逆映射，设$B \oplus \Omega$与$\Omega = \Omega_{B/A}$构成具有乘积$(b, \omega)(b', \omega') = (bb', b\omega' + b'\omega)$的环。映射$b \otimes c \mapsto (bc, b\,dc)$是环的同态$B \otimes_A B \to B \oplus \Omega$。它将$I$映射到$0 \oplus \Omega$，因此将$I^2$映射到$0$。我们得到一个线性映射$I/I^2 \to \Omega$，满足$\delta(b) \mapsto db$。它与@eq:smo-diagonal互为逆映射，因为$\delta(b)$生成$I/I^2$，而$db$生成$\Omega$。
:::

::: lean prop:smo-diagonal
:::

这个证明中的环在一般情况下都很有用。对于一个同态 $B \to C$ 和一个 $C$-模 $M$，令 $C \oplus M$ 为具有 $(c, m)(c', m') = (cc', cm' + c'm)$ 的环。对于 $M = C$，它就是 $C[\varepsilon]$。从 $B$ 到 $C \oplus M$ 的映射 $b \mapsto (b, D(b))$ 是一个 $A$-代数同态，当且仅当 $D$ 是一个 $A$-导数。因此，导数是一个切向量，其值在模中。

::: check chk:smo-kaehler
1. 计算 $\Omega_{B/A}$ 对于 $B = A/I$ 和 对于 $B = A[x]/(x^2 - x)$。
2. 在节点对应的$\Omega_{B/k}$中，找出一个元素$\omega \neq 0$，满足$x\omega = 0$和$y\omega = 0$。
3. 设$k$的特征为$p$。证明对所有$b$在$k$-代数$B$中，有$d(b^p) = 0$。
4. 把$b = x^2$中的$\delta(b)$写成$k[x] \otimes_k k[x] = k[x, y]$中的形式，并模$(y - x)^2$化简。
:::
