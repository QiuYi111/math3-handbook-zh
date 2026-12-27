---
title: 答案与解法
---

## 自我检测

::: answer chk:bsth-opening
1. 细分之前，没有顶点被固定，生成元把边反转。细分之后，它固定中间的新顶点，并交换两半。商图是一条边。
2. $H$的指数是$2$。所以$H \backslash T$有$2$个顶点和$4$条边，其秩为$4 - 2 + 1 = 3$。
3. 不能。阶为$3$的元素$g$不会反转任何边，否则$g = (g^2)^2$就会固定这条边的两个端点。所以自由作用将不反转任何边，而由@thm:bsth-free可知该群是自由的。
:::

::: answer chk:bsth-amalgam
1. 这个群是$B$。顶点$B$与每个陪集的一个顶点$bA$相连，这些顶点的度为$1$。因此，这棵树是一个有$[B : A]$条边的星形图。
2. 这个共轭的元素是$s \langle u \rangle s^{-1} = \{ 1, sus, su^2s \}$。
3. $bab^{-1}a^{-1} = b \cdot a \cdot b^2z^{-1} \cdot az^{-1} = bab^2a \, z^{-2}$。正规形是$(b, a, b^2, a; z^{-2})$。
:::

::: answer chk:bsth-hnn
1. 第一个词是约化的，因为$a^2 \notin D = \langle a^3 \rangle$。所以它不是$1$。在第二个词中，$ta^2t^{-1}$是一个掐缩，被替换为$a^3$。所以这个词是$1$。
2. 每个顶点上有一条边出发、一条边终止。因此这棵树是一条直线，$t$把它移动一步，$a$固定它的所有点。
3. $C$和$D$在$B$中的指数是$2$。因此每个顶点有两条边出发、两条边终止，所有价数都是$4$。
:::

::: answer chk:bsth-graphs
1. 这个群是$\mathbb{Z}/2 * \mathbb{Z}/2 = D_\infty$，所有价数都是$2$。所以这棵树是一条直线。
2. 所有字母$t_e$都是$1$，且没有其他关系。因此，这个群是$G_{v_1} * G_{v_2} * G_{v_3}$。
3. 它是所有从$v$出发的边$e$对应的$[G_v : \alpha_e(G_e)]$之和，加上所有终止于$v$的边对应的$[G_v : \omega_e(G_e)]$之和。在$v$上的环给出两项。
:::

::: answer chk:bsth-structure
1. 商图有一个顶点和两条环边，边群都是平凡群。所以$G = G_v * F_2$。
2. $H$与因子的每个共轭只在$1$处相交，所以$H$是自由群。设$T$为@thm:bsth-kurosh证明中的树。$H$的指数是$2$。所以$H \backslash T$有$6$条边，有$2$个顶点位于中心上方，再加上每个因子一个顶点，因为该因子在$H$的两个陪集上传递作用。由@eq:bsth-rank可知秩为$6 - 5 + 1 = 2$。
3. 不是。由@thm:bsth-kurosh可知，这样的子群是一个自由群与若干有限群的自由积。$\mathbb{Z}^2$是无挠的，因此它会是自由群。但在所有元素都交换的自由群中，秩至多为$1$。
:::

::: answer chk:bsth-modular
1. 第三个向量是$(1, 0) + (2, 1) = (3, 1)$或$(2, 1) - (1, 0) = (1, 1)$，相差一个符号。
2. 一个自由群是无挠群，因此由@cor:bsth-sl2-free可知，其指数被$12$整除或为无穷大。
3. 它是$R^2 = (-SU)^2 = SUSU$的。
:::

::: answer chk:bsth-stallings
1. 在$\{ \pm I \} \cong \mathbb{Z}/2$上方。该群含有指数有限的$F_2$，所以它有无穷多个端点。
2. $\mathbb{Z}^2$有一个端点（@prop:gend-product），因此由@thm:bsth-stallings可知，它不在有限群上分裂。它是$\langle a \rangle \cong \mathbb{Z}$的HNN扩张，满足$C = D = \langle a \rangle$。所以它在$\mathbb{Z}$上分裂。
3. $G$在其上分裂的有限群是平凡的，仅仅因为$G$是无挠的。$SL(2, \mathbb{Z})$在$\{ \pm I \}$上分裂。它不是两个非平凡群的自由积，因为由@exr:bsth-centre这样的自由积中心是平凡的，但$-I$是中心元。所以@thm:bsth-kurosh不适用。
:::

::: answer chk:bsth-fa
1. $\mathbb{Q}$不是有限生成的。$\mathbb{Z}^2$到$\mathbb{Z}$有满同态。$SL(2, \mathbb{Z})$是一个合并（@thm:bsth-sl2），所以条件3不成立。
2. 在@ex:bsth-three的细分直线上，设$a(x) = -x$，$b(x) = 1 - x$。它们固定顶点$0$和$\frac12$，所以$k = 1$。乘积$ab$是$x \mapsto x - 1$，是平移$\ell = 2$条边。
3. 在有三个顶点的圆中，取三条边及其端点。两条边有一个公共顶点，没有一个顶点位于三条边上。
:::

::: answer chk:bsth-computing
1. 到目前为止，当字母$t$出现时，词是$t^{-1}a^3$。由于$3$整除$3$，我们把$t^{-1}a^3t$替换为$a^2$。接下一个$a^2$，得到$a^4$，然后是$a^4t^{-1}$。这就是输出。
2. 同一个词，因为每个元素只有一个正规形式（@thm:bsth-amalgam-normal）。
:::

## 练习题

::: solution exr:bsth-circle
有三个顶点轨道，分别是$0$、$1$和$2$，以及三个边轨道。商图是一个具有三个顶点和三条边的圆圈。该作用是自由的，且@eq:bsth-rank给出秩$3 - 3 + 1 = 1$，这符合$\mathbb{Z}$的要求。
:::

::: solution exr:bsth-five-letters
我们有$u^5 = u^2$、$s^3 = s$、$u^{-2} = u$和$u^3 = 1$。所以这个词是$su^2su \cdot s1s \cdot us = su^2s \cdot u \cdot us = su^2su^2s$，有五个字母。它的逆是$su^{-2}su^{-2}s = susus$。
:::

::: solution exr:bsth-valences
价数是指数$[\mathbb{Z}/4 : \mathbb{Z}/2] = 2$和$[\mathbb{Z}/6 : \mathbb{Z}/2] = 3$。$A *_C B$的树是直线，当且仅当所有价数都是$2$，即当且仅当$[A : C] = [B : C] = 2$。
:::

::: solution exr:bsth-fa-quotient
设$q \colon G \to Q$是满射，$Q$在树上无翻转作用。则$G$通过$g \cdot x = q(g)x$作用，也无翻转作用。因此$G$固定一个顶点，$Q = q(G)$固定同一个顶点。
:::

::: solution exr:bsth-free-in-amalgam
设$x = bab'^{-1}$和$y = axa^{-1}$。我们断言它们是自由群的一个基。

对$k \geq 1$，幂$x^k$是乘积
$$ b \, a \, (b'^{-1}b) \, a \, (b'^{-1}b) \cdots a \, b'^{-1} . $$
由于$bC \neq b'C$，元素$b'^{-1}b$不在$C$中。所以这是一个约化积，以来自$B \setminus C$的因子开头和结尾。它的逆$x^{-k}$也是这种约化积。现在取一个由$x$和$y$组成的非空约化词。它是交替的幂$x^k$和$y^l = ax^la^{-1}$之积，其中$k, l \neq 0$。一个$x^k$之后是因子$a$或者结束，两个$x$的幂之间是$ax^la^{-1}$。因此我们得到正长度的约化积，因子$a^{\pm 1}$来自$A \setminus C$。由@cor:bsth-amalgam-reduced可知，它不是$1$。
:::

::: solution exr:bsth-centre
设$z$在中心中且不在$C$中。把$z = g_1 \cdots g_n$写成约化积。由对称性，可设$g_1 \in A \setminus C$。

- 设$g_n \in A \setminus C$。取$b \in B \setminus C$。则$bz$是长为$n + 1$的约化积，以$B$开头，而$zb$是以$A$开头的约化积。由@cor:bsth-amalgam-reduced可知它们不同。
- 设$g_n \in B \setminus C$。则$n \geq 2$。取$a \in A \setminus C$。乘积$za$是长为$n + 1$的约化积。在$az$中，因子$a$和$g_1$合并，所以$az$是长为$n$或$n - 1$的约化积。因此$az \neq za$。

在两种情况下，$z$都不在中心，矛盾。
:::

::: solution exr:bsth-trefoil
这个群是$\langle a \rangle$和$\langle b \rangle$沿$C = \langle z \rangle$的合并，满足$z = a^2 = b^3$（@ex:bsth-normal-forms）。$C$与两个因子都不同，所以由@exr:bsth-centre可知中心包含在$C$中。反过来，$z$是$a$的幂，也是$b$的幂，所以它与两个生成元都交换。因此中心是$\langle z \rangle$。它是无限的，因为$\langle a \rangle \cong \mathbb{Z}$是合并的子群。
:::

::: solution exr:bsth-hnn-torsion
设$g$在$G = A *_\varphi$中是有限阶元。在$g$的所有共轭元的所有词中，取稳定字母个数$n$最少的一个。假设$n \geq 1$。再用$A$中一个元素共轭一次，这个词就是
$$ w = t^{\varepsilon_1}g_1t^{\varepsilon_2}g_2 \cdots t^{\varepsilon_n}g_n . $$
它没有掐缩，因为掐缩可以消去。对某个$k \geq 1$，我们有$w^k = 1$在$G$中。由@thm:bsth-britton可知，词$ww \cdots w$有一个掐缩。它必定出现在两个$w$的副本相接处，所以它是$t^{\varepsilon_n}g_nt^{\varepsilon_1}$。掐缩中的两个符号不同，所以$n \geq 2$。共轭
$$ t^{-\varepsilon_1}wt^{\varepsilon_1} = g_1t^{\varepsilon_2}g_2 \cdots t^{\varepsilon_n}g_nt^{\varepsilon_1} $$
有同样数目的稳定字母，即$n$个，并在末端有一个掐缩。消去它之后，剩下$n - 2$个稳定字母。这与$w$的选取矛盾。所以$n = 0$，且$g$与$A$中一个元素共轭。
:::

::: solution exr:bsth-bs-finite
假设$|m| \neq 1$，$|n| \neq 1$和$|m| \neq |n|$。那么$m$不能整除$n$，或者$n$不能整除$m$。关系$ta^mt^{-1} = a^n$等同于$t^{-1}a^nt = a^m$，所以我们如果将$t$替换为$t^{-1}$，就可以交换$m$和$n$。因此我们可以假设$m$不能整除$n$。令$d$为$m$和$n$的最大公约数。那么$m$不能整除$d$。我们考察
$$ w = [ta^dt^{-1}, a] = ta^dt^{-1} \, a \, ta^{-d}t^{-1} \, a^{-1} . $$

*$w \neq 1$在$BS(m, n)$中的情况。* 我们有$a^{\pm d} \notin \langle a^m \rangle$，且$a \notin \langle a^n \rangle$，因为$|n| \neq 1$。所以这个词没有掐缩，@thm:bsth-britton适用。

*每个有限商中的$w = 1$。* 我们把$a$和$t$也用来表示它们的像。元素$a^m$和$a^n$共轭，所以阶相同。有限循环群对每个可能的阶只有一个子群。所以$\langle a^m \rangle = \langle a^n \rangle$。这个群包含$a^d$，因为$d$是$m$和$n$的组合。所以对某个$j$有$a^d = a^{mj}$，且$ta^dt^{-1} = a^{nj}$与$a$交换。

所以没有有限商能显示$w$不是$1$，该群不是剩余有限的。
:::

::: solution exr:bsth-fa-amalgam
$H$在$A *_C B$的树上（@thm:bsth-amalgam-tree）无翻转地作用。因此它固定一个顶点$gA$或$gB$，且它属于稳定子$gAg^{-1}$或$gBg^{-1}$。

设$f \colon SL(3, \mathbb{Z}) \to SL(2, \mathbb{Z})$是同态。由@thm:bsth-sl3和@exr:bsth-fa-quotient可知，像具有性质FA。由第一部分和@thm:bsth-sl2可知，它包含在$\langle S \rangle$或$\langle U \rangle$的一个共轭中。所以像是交换的。但每个矩阵$e_{ij}$都是交换子，所以$f(e_{ij}) = 1$。它们生成$SL(3, \mathbb{Z})$，所以$f$是平凡的。
:::

::: solution exr:bsth-area
设$G = BS(1, 2) = \langle a, t \mid r \rangle$，其中$r = tat^{-1}a^{-2}$，并设$w_n = [t^nat^{-n}, a]$。群环$\mathbb{Z}[G]$的元素是有限和$\sum k_g g$，其中$k_g$为整数，群从两侧乘它们。

*记账法。* 由$a$和$t$组成的词$w$是凯莱图中从$1$出发的一条路径。设$\alpha(w) \in \mathbb{Z}[G]$为正向经过每条从$g$到$ga$的边时$+g$之和，加上反向经过该边时$-g$之和。若词中字母抵消，则$\alpha(w)$不变。我们有$\alpha(vw) = \alpha(v) + v\alpha(w)$。所以$\alpha(uru^{-1}) = u\alpha(r)$，因为$uru^{-1}$正向和反向经过$u$的路径。$r$的路径先正向经过$t$处的边，然后反向经过$a$和$1$处的边。所以
$$ \alpha(r) = t - a - 1 . $$

*该账户知道这些圆盘。* 设$w = \prod_{i=1}^N u_ir^{\varepsilon_i}u_i^{-1}$为自由群中的元素。则$\alpha(w) = c \, (t - a - 1)$对$c = \sum_i \varepsilon_iu_i \in \mathbb{Z}[G]$成立。对于$c = \sum k_g g$，设$\|c\| = \sum |k_g|$。因此$\|c\| \leq N$。我们断言$c$只依赖于$\alpha(w)$。若$c(t - a - 1) = c'(t - a - 1)$且$c \neq c'$，则设$h$为$c - c'$中元素的最大高度。群元素的高度是$t$的指数之和。在$(c - c')(t - a - 1)$中，只有$t$的项高度为$h + 1$，且它们不会相互抵消。因此乘积不是$0$，矛盾。所以$\operatorname{Area}(w) \geq \|c\|$对唯一满足$\alpha(w) = c(t - a - 1)$的$c$成立。

*词$v_n = t^nat^{-n}a^{-2^n}$。* 它的路径给出$\alpha(v_n) = t^n - \sum_{i=0}^{2^n-1} a^i$。对于$0 \leq j < n$，设
$$ q_j = \sum_{i=0}^{2^{n-1-j}-1} a^{i2^{j+1}} , \qquad c_n = \sum_{j=0}^{n-1} q_jt^j . $$
在$G$中我们有$t^ja = a^{2^j}t^j$。所以$q_jt^j(a + 1) = q_j(1 + a^{2^j})t^j$。对于$j \geq 1$，这是$q_{j-1}t^j$；对于$j = 0$，它是$\sum_{i=0}^{2^n-1} a^i$。和$c_n(t - a - 1) = \sum_j q_jt^{j+1} - \sum_j q_jt^j(a + 1)$中大多数项抵消，剩下$q_{n-1}t^n = t^n$和$-\sum_i a^i$。所以$c_n(t - a - 1) = \alpha(v_n)$。项的个数是$\|c_n\| = \sum_{j=0}^{n-1} 2^{n-1-j} = 2^n - 1$。

*下界。* 在自由群$w_n = v_n \cdot av_n^{-1}a^{-1}$中，由于$a^{-2^n}$和$a^{2^n}$在字母$a$周围相互抵消。因此$\alpha(w_n) = (1 - a)\alpha(v_n)$，而$w_n$对应的元素是$(1 - a)c_n$。$c_n$的项是$a^kt^j$，其中$k$为偶数；$ac_n$的项中$k$为奇数。各元素$a^kt^j$互不相同。因此没有抵消，故$\operatorname{Area}(w_n) \geq 2(2^n - 1)$。

*上界。* 我们对$n$作归纳，证明$\operatorname{Area}(v_n) \leq 2^n - 1$。当$n = 1$时，有$v_1 = r$。在自由群中
$$ v_n = \bigl( tv_{n-1}t^{-1} \bigr) \bigl( ta^{2^{n-1}}t^{-1}a^{-2^n} \bigr) . $$
第二个因子是$f_k = (tat^{-1})^k a^{-2k}$，其中$k = 2^{n-1}$。我们有$f_1 = r$和$f_k = \bigl( tat^{-1} \, f_{k-1} \, ta^{-1}t^{-1} \bigr) r$，所以$f_k$是$k$个$r$的共轭之积。因此$v_n$的面积至多为$2^{n-1} - 1 + 2^{n-1} = 2^n - 1$，且$\operatorname{Area}(w_n) \leq 2(2^n - 1) = 2^{n+1} - 2$。
:::

::: solution exr:bsth-two-generators
设$C$为可数群，设$c_1, c_2, \dots$为它元素的一个列表；若$C$有限，列表可含重复项。设$F$是以$x, y$为基的自由群，并设$A = C * F$。我们令
$$ u_n = x^nyx^{-n} \quad (n \geq 0) , \qquad v_0 = x , \qquad v_n = c_n \, y^nxy^{-n} \quad (n \geq 1) . $$

*各$u_n$构成一个自由子群的基。* 取由$u_n$组成的非空约化词。它是$x^{n_1}y^{\pm 1}x^{-n_1}x^{n_2}y^{\pm 1}x^{-n_2} \cdots$。两个字母$y^{\pm 1}$之间是$x$的幂。若其指数为$0$，则$n_i = n_{i+1}$，且两个符号相等，因为该词是约化的。因此没有字母$y^{\pm 1}$抵消，该词不是$1$。

*各$v_n$构成一个自由子群的基。* 同态$A \to F$在$C$上平凡、在$F$上为恒等映射，它把$v_n$映到$y^nxy^{-n}$。由第一步，交换$x$和$y$，这些元素是一个自由群的基。各$v_n$之间的一个关系会给出其像之间的同一关系。因此不存在这种关系。

所以$u_n \mapsto v_n$定义了这两个子群之间的同构$\varphi$。设$G = A *_\varphi$，且对所有$n$有$tu_nt^{-1} = v_n$。由@thm:bsth-britton，$A$是$G$的子群，$C$也是。

*$y$和$t$生成$G$。* 设$K = \langle y, t \rangle$。当$n = 0$时，得$x = tyt^{-1} \in K$。所以所有$u_n$都在$K$中，所有$v_n = tu_nt^{-1}$也都在其中。因此对每个$n \geq 1$，都有$c_n = v_n \cdot (y^nxy^{-n})^{-1} \in K$。所以$K$包含$C$、$x$、$y$和$t$，以及$K = G$。
:::

::: solution exr:bsth-random-matrices
函数`Factor`在`examples/G17/trees`中是@alg:bsth-sl2，测试`TestLengths`完成此练习。对于每一矩阵，它从$1$到$10^6$中随机选取两个互素的数作为第一列。扩展欧几里得算法给出第二列，其行列式为$1$。然后，测试将该矩阵写成一个词，并再次乘以该词。所有$200$个乘积都是正确的。

最短的词有$64$个字母，排序后居中的词有$114$个字母，最长的词有$2131$个字母。矩阵$R$和$L$各有两个字母。所以长度约为第一列欧几里得算法中商之和的两倍。一个很大的商就足以得到长词，例如$R^q$，它有$2q$个字母。
:::

::: solution exr:bsth-lean-orders
这些矩阵是`SpecialLinearGroup (Fin 2) ℤ`中的元素，它们之间的等式可通过计算来判定。

```lean
import Mathlib
open Matrix

def S : SpecialLinearGroup (Fin 2) ℤ := ⟨!![0, -1; 1, 0], by decide⟩
def U : SpecialLinearGroup (Fin 2) ℤ := ⟨!![0, -1; 1, 1], by decide⟩

theorem S_sq : S ^ 2 = -1 := by decide
theorem U_cube : U ^ 3 = -1 := by decide

theorem orderOf_S : orderOf S = 4 := by
  refine orderOf_eq_prime_pow (p := 2) (n := 1) ?_ ?_ <;> decide

theorem orderOf_U : orderOf U = 6 := by
  rw [orderOf_eq_iff (by norm_num)]
  refine ⟨by decide, fun m hm hm0 => ?_⟩
  interval_cases m <;> decide
```

对于$S$，引理需要$S^2 \neq 1$和$S^4 = 1$，因为$4$是素数$2$的幂。对于$U$，我们检验所有$0 < m < 6$处的$U^6 = 1$和$U^m \neq 1$。
:::
