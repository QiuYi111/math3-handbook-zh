---
title: 这个映射是遍历的
---

二倍映射是遍历的，因为$T^n$将每个二进制区间均匀地拉伸到整个空间。$G^n$的分支不是直线。但它们仅略有弯曲，且弯曲程度不随$n$增长。

::: definition def:gkm-distortion (有界畸变)
设$T$是区间上的映射，且设$C \ge 1$。如果对每个$n \ge 1$和每个使$T^n$为单一分支的区间$J$，以及$J$内部的所有$x, x'$，都有$\lvert (T^n)'(x) \rvert \le C \, \lvert (T^n)'(x') \rvert$，我们就说$T$的迭代具有**有界畸变**，常数为$C$。
:::

::: lemma lem:gkm-distortion (高斯映射的畸变)
设$I = I(a_1, \dots, a_n)$为一个秩为$n \ge 1$的区间，且$r = \frac{q_{n-1}}{q_n} \in [0, 1]$。

1. 在$I$上，函数$G^n$的导数绝对值介于$q_n^2$与$4 q_n^2$之间。因此，函数$G$的迭代具有常数为$4$的有界变形。
2. 取$I$上的一个均匀分布的随机点。则$G^n x$具有密度
$$ h(t) = \frac{1 + r}{(1 + rt)^2} \qquad (0 < t < 1) , $$ {#eq:gkm-density}
和 $\frac12 \le h \le 2$。
3. 对于每个贝氏集 $E \subseteq [0, 1)$，
$$ \tfrac12 \, m(E) \, m(I) \le m(I \cap G^{-n}E) \le 2 \, m(E) \, m(I) . $$ {#eq:gkm-quasi}
:::

::: proof
1. 在$x = \psi_w(t)$处，$G^n$的导数是$\psi_w'(t)^{-1}$，因此由@eq:gkm-derivative可知其绝对值为$(q_n + q_{n-1}t)^2$，且具有$0 < t < 1$。
2. 由@eq:gkm-length可知，在$t$处的密度为$\frac{\lvert \psi_w'(t) \rvert}{m(I)} = \frac{q_n (q_n + q_{n-1})}{(q_n + q_{n-1} t)^2}$。将分子和分母同除以$q_n^2$。函数$h$关于$t$单调不增，所以$h \le h(0) = 1 + r \le 2$且$h \ge h(1) = \frac{1}{1 + r} \ge \frac12$。
3. 中间项是 $m(I) \int_E h \, dm$。
:::

第3部分中的界对所有等级的所有区间都相同（@fig:gkm-distortion）。所以$n$位之后的数字只微弱地依赖于前面的数字。我们用这一点代替独立性。

::: figure fig:gkm-distortion {fig=n16-gkm-distortion width=0.75}
一个等级为$n$的区间中随机点$x$（其高斯测度分布）对应$G^n x$的密度$h$：字形$(1)$、$(1, 1)$、$(3)$和$(7, 15, 1)$。所有密度都介于虚线$\frac12$和$2$之间。
:::

::: theorem thm:gkm-ergodic (高斯映射的遍历性)
该系统$([0, 1), \mu, G)$是遍历的。
:::

::: proof
设$B$为一个博雷尔集，满足$G^{-1}B = B$和$\mu(B) > 0$。则由@eq:gkm-compare得$m(B) > 0$。对于秩为$n$的区间$I$，有$B = G^{-n}B$，而@eq:gkm-quasi给出$m(I \cap B) \ge \frac12 \, m(B) \, m(I)$。由@eq:gkm-open可知，可以将这些不等式相加，得到对每个开集$U \subseteq (0, 1)$成立的$m(U \cap B) \ge \frac12 m(B) m(U)$。

设$C = (0, 1) \setminus B$和$\varepsilon > 0$。由@thm:omeas-regularity知，存在一个开集$U$，满足$C \subseteq U \subseteq (0, 1)$和$m(U \setminus C) < \varepsilon$。由于$U \cap B \subseteq U \setminus C$，可得$\frac12 m(B) m(C) \le \frac12 m(B) m(U) \le m(U \cap B) < \varepsilon$。这对每个$\varepsilon$都成立，因此$m(C) = 0$。由@eq:gkm-compare、$\mu(C) = 0$和$\mu(B) = 1$。
:::

第6.6节证明了该系统甚至是混合的（@cor:gkm-mixing）。

::: corollary cor:gkm-unique (仅有一个不变密度)
设$\nu$是定义在$[0, 1)$上的概率测度，对每个博雷尔集$E$有$\nu(G^{-1}E) = \nu(E)$，且假设$\nu$关于$m$具有密度。则$\nu = \mu$。
:::

::: proof
设$E$为一个博雷尔集。由@cor:bkh-time-space可知，平均值$\frac1N \sum_{n < N} 1_E(G^n x)$在除一个测度为$m(Z) = 0$的集合$Z$外趋于$\mu(E)$。由于$\nu$具有密度，故有$\nu(Z) = 0$。每个平均值关于$\nu$的积分等于$\nu(E)$，且这些平均值不超过$1$。因此，由控制收敛定理（@thm:mct-dominated）得$\nu(E) = \mu(E)$。
:::

还有其他没有密度的不变概率，例如位于$[0; 1, 1, 1, \dots]$的点质量。

::: check chk:gkm-ergodic
1. 求 $h$ 对 $w = (1)$ 的导数，并验证 $\int_0^1 h \, dt = 1$。
2. 给出$\{ x \in I(5, 5, 5) : a_4(x) = 1 \}$的长度的一个下界，利用@eq:gkm-quasi，无需精确数值。
:::
