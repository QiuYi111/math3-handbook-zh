---
title: 表示定理
---

**形式表示定理**将一个闭形式转化为自伴算子。其证明是形式域中的Riesz-Fréchet定理。

::: theorem thm:qfrm-representation (形式的表示定理)
设$q$为一个闭形式，且其下界为$m$。存在唯一的自伴算子$A$，满足$D(A) \subset Q(q)$和
$$ q(u, v) = \langle u, A v \rangle \qquad (u \in Q(q), \ v \in D(A)) . $$
此外：

1. $A \ge m$，和 $\inf \sigma(A) = \inf \{ q(u) : u \in Q(q), \ \lVert u \rVert = 1 \}$。
2. $D(A)$是$q$的形式核心。
3. $Q(q) = D((A - m)^{1/2})$，以及$q(u, v) = \langle (A - m)^{1/2} u, (A - m)^{1/2} v \rangle + m \langle u, v \rangle$在$Q(q)$上。
4. $D(A)$是满足如下条件的$v \in Q(q)$的集合：存在$f \in \mathcal{H}$，使对所有$u \in Q(q)$都有$q(u, v) = \langle u, f \rangle$；此时有$A v = f$。

反过来，对每个自伴算子$A \ge m$，第3部分的右边定义了$D((A - m)^{1/2})$上的一个闭形式，其算子为$A$。
:::

::: proof
将$(1 - m) \lVert u \rVert^2$加到$q$上，会把$1 - m$加到$A$上，且不改变任何陈述，因此我们可以假设$m = 1$。然后得到$\langle u, v \rangle_q = q(u, v)$和$\lVert u \rVert \le \lVert u \rVert_q$。

*逆算子。* 对于$f \in \mathcal{H}$，$u \mapsto \langle f, u \rangle$是希尔伯特空间$Q(q)$上的有界线性泛函，因为$|\langle f, u \rangle| \le \lVert f \rVert \lVert u \rVert_q$。由@thm:hilb-riesz-frechet可知，存在唯一的$G f \in Q(q)$满足$\langle f, u \rangle = q(G f, u)$，即
$$ q(u, G f) = \langle u, f \rangle \qquad (u \in Q(q)) . $$ {#eq:qfrm-inverse}
$G$是线性的，且$u = G f$得出$\lVert G f \rVert_q^2 = \langle G f, f \rangle \le \lVert G f \rVert_q \lVert f \rVert$，所以$\lVert G f \rVert \le \lVert G f \rVert_q \le \lVert f \rVert$。由$u = G g$、$\langle G g, f \rangle = q(G g, G f) = \langle g, G f \rangle$，可知$G$是自伴随的。若$G f = 0$，则$f \perp Q(q)$，所以$f = 0$。若$w \in Q(q)$对所有$f$都有$q(w, G f) = \langle w, f \rangle = 0$，则$w = 0$。因此$\operatorname{ran} G$在形式范数下稠密于$Q(q)$，也在$\mathcal{H}$中。

*算子.* 设 $A = G^{-1}$，满足 $D(A) = \operatorname{ran} G$。对于 $v = G f$ 和 $v' = G f'$，有 $\langle v, A v' \rangle = \langle G f, f' \rangle = \langle f, G f' \rangle = \langle A v, v' \rangle$，因此 $A$ 是对称的，其值域为 $\mathcal{H}$。由 @prop:sadj-real-point 与实点 $0$，得 $A$ 为自伴算子。@eq:qfrm-inverse 与 $v = G f$ 构成恒等式 $q(u, v) = \langle u, A v \rangle$。

*第1、2和第4部分。* $\langle v, A v \rangle = q(v) \ge \lVert v \rVert^2$，所以 $A \ge 1$。第2部分是 $\operatorname{ran} G$ 的密度，由此可得，$Q(q)$ 中单位向量上 $q(u)$ 的下确界等于 $D(A)$ 上的下确界，即为 $\inf \sigma(A)$，由 @eq:qfrm-bottom 得出。对于第4部分，若对所有 $u$ 都有 $q(u, v) = \langle u, f \rangle$，则对所有 $u \in Q(q)$ 都有 $q(u, v - G f) = 0$，而 $u = v - G f$ 给出 $v = G f \in D(A)$，其中包含 $A v = f$。

*唯一性。* 如果 $A'$ 是自伴的，且具有 $D(A') \subset Q(q)$ 和 $q(u, v) = \langle u, A' v \rangle$，根据第4部分可得 $A' \subset A$，再由 @prop:sadj-maximal 得到 $A' = A$。

*第三部分.* 设 $B = A^{1/2}$（@def:spub-functional-calculus）。由 @prop:spub-integral，$D(A) \subset D(B)$，$\langle B u, B v \rangle = \langle u, A v \rangle = q(u, v)$对 $u, v \in D(A)$，且由 $\lVert B x \rVert^2 = \int \lambda \, d\mu_x \ge \lVert x \rVert^2$对 $x \in D(B)$。$D(A)$是 $B$的核心：因为 $x \in D(B)$，$x_n = E([0, n]) x \in D(A)$，$x_n \to x$和 $B x_n = E([0, n]) B x \to B x$。所以 $D(B)$，且由第二部分知 $Q(q)$是 $D(A)$在相同范数下的完备化，两者均由 $\mathcal{H}$中相同的柯西序列的极限构成。因此 $Q(q) = D(B)$和 $q(u, v) = \langle B u, B v \rangle$成立。撤销平移可得第三部分，因为 $\int (\lambda + 1 - m) \, d\mu_x = \int (\lambda - m) \, d\mu_x + \lVert x \rVert^2$。

*逆命题。* 对于$A \ge m$，第3部分中形式的范数是闭算子$(A - m)^{1/2}$的图形范数，因此该形式是闭的。由于$(A - m)^{1/2}$是自伴的，故对$u \in D((A - m)^{1/2})$和$v \in D(A)$有$\langle (A - m)^{1/2} u, (A - m)^{1/2} v \rangle = \langle u, (A - m) v \rangle$，因此形式在$(u, v)$处的取值为$\langle u, A v \rangle$，唯一性表明其对应算子为$A$。
:::

闭形式与有下界的自伴算子一一对应。我们称$A$为$q$的算子，称$q$为$A$的闭形式；$Q(A) = Q(q)$是$A$的型域。证明中的映射$G$是希尔伯特空间$Q(q)$中拉克斯—米尔格拉姆定理（@thm:hilb-lax-milgram）的解算子。

## 形式作为极限

对于具有闭式解$q$的$A \ge 0$，热算子恢复$q$。设$u \in \mathcal{H}$和$t > 0$。由@prop:spub-integral，
$$ \frac1t \langle u, (1 - e^{-tA}) u \rangle = \int \frac{1 - e^{-t\lambda}}{t} \, d\mu_u(\lambda) . $$
由于$(1 - e^{-s})/s$在$s > 0$上递减，被积函数增加到$\lambda$当$t \downarrow 0$趋近于。由单调收敛（@thm:mct-monotone）及第3部分，
$$ \lim_{t \to 0} \frac1t \langle u, (1 - e^{-tA}) u \rangle = \int \lambda \, d\mu_u = \begin{cases} q(u) , & u \in Q(q) , \\ \infty , & u \notin Q(q) , \end{cases} $$ {#eq:qfrm-form-limit}
且该极限是递增的。@sec:qfrm-positivity中使用了它。

::: check chk:qfrm-representation
1. 设$A$为在$\ell^2$的$k$-个坐标上的乘以$(k\pi)^2$的运算，作用于$k \ge 1$。求其闭式表达及形式域。
2. 对于第一部分的形式，求证在移至$m = 1$之后的算子$G$。
:::
