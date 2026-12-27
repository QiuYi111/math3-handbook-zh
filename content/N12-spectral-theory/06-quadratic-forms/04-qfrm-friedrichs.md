---
title: 弗里德里希斯扩展
---

对称算子$S \ge m$在$D(S)$上给出形式$q_S$。表示定理将其闭包转化为$S$的一个自伴扩展，无需计算缺陷指数。

::: theorem thm:qfrm-friedrichs (弗里德里希斯扩展)
设$S$为一个定义在稠密集上的对称算子，且具有$S \ge m$。则：

1. 形式$q_S$是可闭合的。设$\bar q_S$为其闭合，$A_F$为$\bar q_S$的算子。
2. $A_F$是$S$和$\inf \sigma(A_F) = \inf \{ \langle u, S u \rangle : u \in D(S), \ \lVert u \rVert = 1 \}$的自伴扩展。
3. $A_F$是$S^*$在$D(S^*) \cap Q(\bar q_S)$上的限制。
4. $A_F$是定义在$Q(\bar q_S)$上的$S$的唯一自伴扩展。
:::

算子$A_F$是$S$的**弗里德里希扩展**。

::: proof
如同表示定理所示，我们可以假设$m = 1$，因此$\lVert u \rVert_q^2 = q_S(u)$。

第一部分：我们检验 @eq:qfrm-closable。令 $u_n \in D(S)$，其中 $\lVert u_n \rVert \to 0$ 和 $q_S(u_n - u_k) \to 0$。该序列以形式范数是柯西序列，因此 $q_S(u_n) \le C$。由于 $S$ 是对称的，
$$ q_S(u_n) = q_S(u_n, u_n - u_k) + \langle S u_n, u_k \rangle . $$
给定$\varepsilon > 0$，选取$N$，使其满足$q_S(u_n - u_k) \le \varepsilon^2$，用于$n, k \ge N$。由正定型的柯西-施瓦茨不等式$q_S$，第一项至多为$C^{1/2} \varepsilon$。对于固定的$n \ge N$，当$k \to \infty$趋于无穷时，第二项趋于$0$。因此，对$n \ge N$有$q_S(u_n) \le C^{1/2} \varepsilon$，且$q_S(u_n) \to 0$成立。

*第二部分.* 设 $v \in D(S)$。恒等式 $\bar q_S(u, v) = \langle u, S v \rangle$ 对于 $u \in D(S)$ 成立，且由形式范数的连续性可知，对所有 $u \in Q(\bar q_S)$ 都成立。由 @thm:qfrm-representation 的第4部分得 $v \in D(A_F)$ 和 $A_F v = S v$。下界由 @thm:qfrm-representation 的第1部分得出，因为 $D(S)$ 是一个形式核心。

*第三部分.* 设 $v \in D(A_F)$ 和 $u \in D(S)$。由第2部分知 $\langle S u, v \rangle = \overline{\bar q_S(v, u)} = \bar q_S(u, v) = \langle u, A_F v \rangle$，所以 $v \in D(S^*)$ 和 $S^* v = A_F v$。反之，设 $v \in D(S^*) \cap Q(\bar q_S)$。对于 $u \in D(S)$，$\bar q_S(u, v) = \overline{\bar q_S(v, u)} = \overline{\langle v, S u \rangle} = \langle u, S^* v \rangle$，且由连续性可知这对所有 $u \in Q(\bar q_S)$ 成立。@thm:qfrm-representation的第4部分给出 $v \in D(A_F)$。

*第四部分.* 若$B$是$S$的自伴扩展，且满足$D(B) \subset Q(\bar q_S)$，则$B = B^* \subset S^*$，因此由第3部分得$B \subset A_F$，且由@prop:sadj-maximal得$B = A_F$。
:::

每一个自伴扩展$B$都由$S$给出，且由$\inf \sigma(B) \le \inf \sigma(A_F)$通过@eq:qfrm-bottom，因为$D(S) \subset D(B)$。因此，弗里德里希扩展具有所有（@fig:qfrm-friedrichs）中的最大下界。

::: example ex:qfrm-friedrichs-interval (区间上的弗里德里希斯扩展)
设 $S = -\frac{d^2}{dx^2}$ 定义在 $C_c^\infty(0, 1)$⊂$L^2(0, 1)$ 上。分部积分得到 $q_S(u) = \int_0^1 |u'|^2 \, dx$，所以 $S \ge 0$；当 $m = 0$ 时，形式范数就是 $H^1(0, 1)$ 的范数。由 @exr:ubd-closure-cc 可知，$C_c^\infty(0, 1)$ 在该范数下的闭包是 $H_0^1(0, 1)$，即所有满足 $u(0) = u(1) = 0$ 的 $u \in H^1(0, 1)$ 构成的集合。所以
$$ Q(\bar q_S) = H_0^1(0, 1) , \qquad \bar q_S(u) = \int_0^1 |u'|^2 \, dx . $$
由@sec:sadj-extensions可知，$S^*$在$H^2(0, 1)$上是$-\frac{d^2}{dx^2}$。定理的第3部分给出$D(A_F) = H^2(0, 1) \cap H_0^1(0, 1)$，因此$A_F$是@ex:sadj-dirichlet的狄利克雷算子$A_D$，且$\inf \sigma(A_D) = \pi^2$是$S$的下界。@sec:sadj-extensions的诺伊曼算子是另一种扩展，其特征函数为$1 \notin H_0^1(0, 1)$，下界为$0$。
:::

::: figure fig:qfrm-friedrichs {fig=n12-qfrm-friedrichs width=0.95}
$S = -\frac{d^2}{dx^2}$ 在 $C_c^\infty(0, 1)$ 上的五个自伴扩张各自的第一特征值，每行一个。只有狄利克雷算子保留了 $S$ 的下界 $\pi^2$（虚线）。@sec:qfrm-extensions 的克赖因扩张有 $0$ 作为二重特征值。
:::

::: check chk:qfrm-friedrichs
1. 设$S \ge m$有自伴闭包$\bar S$。证明$A_F = \bar S$。
2. 证明兰兰算子@sec:sadj-extensions与$h > 0$在@ex:qfrm-friedrichs-interval中的形式不是本算子$S$的弗里德里希扩展，无需计算其特征值。
:::
