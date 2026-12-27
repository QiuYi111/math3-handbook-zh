---
title: 答案与解法
---

## 自我检测

::: answer chk:erg-averages
1. 轨道经过$0, \frac14, \frac12, \frac34$，取值为$1, 0, -1, 0$。所以当$n \equiv 1$或$2 \pmod 4$时为$A_n \varphi(0) = 1/n$，否则为$0$。
2. 轨道以$S(x) \approx 3x^2$的速率趋向于$0$，所以$\sum_k x_k$收敛到约$2.128$，且$A_n = (\sum_{k<n} x_k)/n$。
3. $|\omega^n - 1| \le 2$ 和 $|\omega - 1| = |e^{\pi i k \alpha}| \, |e^{\pi i k \alpha} - e^{-\pi i k \alpha}| = 2|\sin \pi k\alpha|$。
:::

::: answer chk:erg-invariant-integrals
1. 泛函为$(1 - t)\varphi(0) + t\varphi(1)$，$t \in [0, 1]$。若$\psi \ge 0$在$[c^2, c]$外、满足$0 < c < 1$时为零，则$\psi \circ f^k$的支撑集只在端点处相交。因此$J(\psi) = J(A_n \psi) \le \|\psi\|/n$，且$J$消去所有在$0$和$1$附近为零的函数。
2. 对可数多个函数而言，对角线法是有效的；但对于不可数多个子列，无法以这种方式嵌套。
3. 两种情况下都不成立：$T(\frac12) = L(\frac12) = 1$，因此$\frac12$不是不动点。
:::

::: answer chk:erg-unique
1. 一个点的空间仅有$J(\varphi) = \varphi(p)$，所以是。一个两点的空间对所有$t$都有$(1 - t)\varphi(p) + t\varphi(q)$，所以不是。
2. 仅当$\alpha$为整数时才成立，此时$R_\alpha$是恒等映射；否则存在某个$\varphi$使$\varphi(0) \ne \varphi(\alpha)$。
3. 由@thm:erg-unique-uniform得$\max_x A_n \varphi(x) \to J(\varphi) = 0$，再由$A_n \varphi \ge 0$得证。
:::

::: answer chk:erg-weyl
1. 排序后的点$0, \frac13, \frac23$给出内部极大值$\frac13, \frac13, \frac13$，因此$D_3^* = \frac13$。
2. 不成立。$e^{2\pi i k/n} \to 1$，因此条件 3 中的平均值趋向于$1$。
3. 若$x_{(i)} = x_{(i+1)}$，计数在该点增加$2/N$，且@eq:erg-sorted中$i$与$i + 1$两项均涵盖此跳跃。
:::

::: answer chk:erg-applications
1. $2^{10} = 1024$的首位数字是$1$，且为$10 \log_{10} 2 = 3.0103$，因此小数部分$0.0103$位于$[0, \log_{10} 2)$之中。
2. $3^n$成立，因为$\log_{10} 3$是无理数（$3^q \ne 10^p$）。$10^n$不成立：它的首位数字始终是$1$。
3. 纤维间的弧互不相交，因此对于每个$k \ge 1$，少于$k + 1$个弧的长度大于$1/k$。每条弧的长度都大于某个$1/k$。
:::

::: answer chk:erg-recurrence
1. 最小集是$\{0\}$和$\{1\}$，回归点是$0$和$1$，因为其余每条轨道都趋向于$0$。
2. 不成立。若$M$是最小集，且$p \in M$是孤立点，则$f(p)$的轨道在$M$中稠密，所以会经过$p$，于是$p$是周期点。那么$p$的轨道是闭不变子集，所以它就是$M$，是有限的。但给定的集合是无限的。
3. $\{0, \frac13, \frac23\}$是@fig:erg-minimal中的排斥周期，它是圆周上同胚的一个最小集，含三个点。
:::

## 练习题

::: solution exr:erg-periodic-average
1. 轨道的前$mp$个点循环经过$m$次，因此总和为$m p J_x(\varphi)$。
2. 轨道上的数值$0, \frac13, \frac23$为$1, -\frac12, -\frac12$。因此，$A_n = 1/n$适用于$n \equiv 1 \pmod 3$，$\frac1{2n}$适用于$n \equiv 2$，$0$适用于$n \equiv 0$。
:::

::: solution exr:erg-identity-integrals
1. 由于$\varphi \circ \mathrm{id} = \varphi$，不变性是自动的。在有限集上，带有$J(1) = 1$的正$J$就是$J(\varphi) = \sum_i t_i \varphi(i)$，其中$t_i = J(\mathbf{1}_{\{i\}}) \ge 0$，$\sum_i t_i = 1$。
2. 理由相同。恒等映射唯一遍历，当且仅当$X$只有一个点，因为两个不同的点$p \ne q$给出两个不同的积分$\varphi(p)$和$\varphi(q)$。
:::

::: solution exr:erg-n-sevenths
1. 不对。区间$[\frac1{14}, \frac2{14})$不含任何点，因此其计数比是$0$，而不是$\frac1{14}$。
2. 每个点$0, \frac17, \ldots, \frac67$各出现$10$次。在$x_{(1)} = 0$处，@eq:erg-sorted的首项是$\frac1{70} - 0$；在$x_{(10)} = 0$处是$\frac{10}{70} = \frac17$。其余各项至多为$\frac17$，所以$D_{70}^* = \frac17$，正如代码所示。对任意$N$，序列中不同点之间的弧长至少为$\frac17$，所以$D_N^* \ge g_{\max}/2 \ge \frac1{14}$。
:::

::: solution exr:erg-benford-seven
1. 由@prop:erg-benford的证明，当$n \log_{10} 2 \bmod 1 \in [\log_{10} 7, \log_{10} 8)$时首位数字是$7$，这是一个长度为$\log_{10} \frac87 = 0.05799$的区间。计数$5797$为$0.05797 \cdot 10^5$。最小的$n$是$46$：$2^{46} = 70368744177664$，且$46 \log_{10} 2 = 13.8474$。
2. 当小数部分落在$[\log_{10} 7.7, \log_{10} 7.8)$中时，$2^n$以$77$开头，所以极限为$\log_{10} \frac{78}{77} = 0.00560$。
:::

::: solution exr:erg-tent-average
1. $T(\frac15) = \frac25$，$T(\frac25) = \frac45$，$T(\frac45) = \frac25$。从$n = 2$起，轨道在$2$-周期上循环，因此平均值趋向于$\frac12 (\frac25 + \frac45) = \frac35$。
2. 由@prop:orb-tent-logistic，$L^k(h(y)) = h(T^k y)$，所以两个和逐项相等。
3. 最接近$0.3$的双倍数是$m/2^{54}$，其中$m$是整数。$2y$和$2 - 2y$在浮点数中都是精确的，并使分母减半，所以经过$53$步后，该点是$\frac12$的倍数，然后是$1$的倍数，然后是$0$的倍数。轨道停在不动点$0$，平均值趋向于$0$。这就是@pit:erg-float-orbit最坏的情形。
:::

::: solution exr:erg-unique-not-minimal
1. 设$\varphi \in C[0, 1]$。由一致连续，$|\varphi(x/2^k) - \varphi(0)| \le \sup_{|t| \le 2^{-k}} |\varphi(t) - \varphi(0)|$对所有$x$，它趋向于$0$。所以$A_n \varphi \to \varphi(0)$一致成立，@thm:erg-unique-uniform中的逆命题给出唯一遍历性。集合$\{0\}$是闭不变集，所以$[0, 1]$不是最小集。
2. $f(x) = x + c \sin^2 \pi x \bmod 1$中$0 < c < 1/\pi$，使$F' > 0$。它唯一的不动点是$0$，每条轨道都趋向于$0$。每条轨道经过闭弧$K \subset (0, 1)$至多$C(K)$次，所以每个不变积分都消去支撑在$K$中的函数，且$J(\varphi) = \varphi(0)$。
:::

::: solution exr:erg-logistic-invariance
1. $\frac2\pi \arcsin \sqrt c$的导数是$\frac2\pi \cdot \frac1{\sqrt{1 - c}} \cdot \frac1{2\sqrt c} = \rho(c)$，且在$c = 0$处两边都为零。
2. $4x(1 - x) \le c$当且仅当$x \le u$或$x \ge 1 - u$，它们是$4x^2 - 4x + c$的根。由对称性，原像的质量为$\frac4\pi \arcsin \sqrt u$。设$\theta = \arcsin \sqrt u \le \frac\pi4$，则$\sin 2\theta = 2\sqrt{u(1 - u)} = \sqrt{L(u)} = \sqrt c$，所以$2\theta = \arcsin \sqrt c$，质量相等。取差可得每个区间$[a, b]$。
:::

::: solution exr:erg-doubling-many
1. 由@prop:erg-periodic-integral，每条周期轨道给出一个不变量，且$D$有任意周期的周期轨道（@prop:orb-doubling-periodic）。
2. 当$D^k(x)$处于零块中且至少还剩$j$个零时，$D^k(x) < 2^{-j}$，$\cos 2\pi D^k(x)$接近$1$。在$01$块内部还剩$j$对时，$D^k(x)$与$\frac13$或$\frac23$的差不超过$2^{-2j}$，此时余弦为$-\frac12$。取$m_k = k!$，第$k$个块至少有$k!$位，而前面的块总共至多$2 \sum_{j<k} j! \le 4 (k-1)!$位。所以结束于时刻$n$的块至少占前$n$位的比例$k/(k + 4)$。零块末端的平均值趋向于$1$，其他块末端的趋向于$-\frac12$。由于除可忽略比例的$k$外均有$-\frac12 \le \cos 2\pi D^k(x) \le 1$，这两个值就是下极限和上极限。
:::

::: solution exr:erg-kac-two-state
1. 首次返回在一步内发生的概率是$1 - a$。对$k \ge 2$，链必须走到第二个状态，停留$k - 2$步再返回，概率为$a (1 - b)^{k-2} b$。
2. 平均值为$(1 - a) + a \sum_{k \ge 2} k (1 - b)^{k-2} b = (1 - a) + a(1 + 1/b) = 1 + a/b$。由$q_1 = b/(a + b)$，这等于$(a + b)/b = 1/q_1$。
:::

::: solution exr:erg-sqrt-n
1. $\sqrt n - m \in [a, b)$表示$(m + a)^2 \le n < (m + b)^2$。这个区间长度为$2m(b - a) + b^2 - a^2$，它包含的整数个数至多为$1$。
2. 对于$M^2 \le N < (M + 1)^2$，完整块$m < M$贡献$(b - a) M^2 + O(M)$，最后一个块最多贡献$2M + 1$。除以$N = M^2 + O(M)$得$b - a + O(1/M)$，在$a, b$上一致成立。
3. 满足$\log n \bmod 1 \in [0, \frac12)$的值是$[e^m, e^{m + 1/2})$中的$n$。在$N = \lfloor e^{m + 1/2} \rfloor$处，它们的比例趋向于$(e^{1/2} - 1)/(e^{1/2} - e^{-1/2}) = 0.62$，而不是$\frac12$。
:::

::: solution exr:erg-compute
1. 对黄金数，$N D_N^* = 1.098, 2.078, 1.347, 2.908, 2.613$；对$\sqrt2$，为$1.289, 1.893, 1.908, 2.511, 2.821$。两者都大致按$\log N$增长，且对黄金数，$N D_N^* / \log N$始终小于$\frac12$。两个数的部分商都有界。
2. 两个表一致，计数见@sec:erg-applications。$4 \le n \le 10^5$的最近接近距离为$1.66 \times 10^{-6}$。
3. 普通求和与$10^6$相差$1.61 \times 10^{-4}$，而补偿求和把$10^6$精确到最后一个比特。
:::

::: solution exr:erg-lean
```lean
import Mathlib.Dynamics.BirkhoffSum.Basic

open Function

/-- At a fixed point the Birkhoff sum over `n` steps is `n • g x`. -/
theorem birkhoffSum_fixed {α M : Type*} [AddCommMonoid M] {f : α → α} {x : α}
    (h : IsFixedPt f x) (g : α → M) (n : ℕ) :
    birkhoffSum f g n x = n • g x := by
  induction n with
  | zero => simp
  | succ n ih => rw [birkhoffSum_succ_apply, ih, (h.iterate n).eq, succ_nsmul]

/-- The same statement from Mathlib. -/
example {α M : Type*} [AddCommMonoid M] {f : α → α} {x : α}
    (h : IsFixedPt f x) (g : α → M) (n : ℕ) :
    birkhoffSum f g n x = n • g x :=
  h.birkhoffSum_eq g n
```

这一步用到$x$是每个迭代的不动点，`IsFixedPt.iterate`，所以新项`g (f^[n] x)`是`g x`。这是@exr:erg-periodic-average的第 1 部分，取$p = 1$。已对照 Mathlib 核对文件。
:::

::: solution exr:erg-krylov-limits
1. 多项式在$C[0, 1]$中由魏尔斯特拉斯定理稠密，且每个$x^m$的平均值收敛。通过对角线论证选取$x^0, x^1, x^2, \ldots$的子列；其余证明不变。
2. 若$A_{n_i} \varphi(x) \to c$，将@thm:erg-krylov-bogolyubov应用于$x_i = x$和$n_i$。另一子序列得到不变积分$J$，以及$J(\varphi) = c$。
3. 兰兰所考虑的有界数列$A_n \varphi(x)$的每一个聚点都是公共值$J(\varphi)$，因此该数列收敛。
:::

::: solution exr:erg-strictly-ergodic
1. 这是@thm:erg-unique-uniform的完整写出形式；用@thm:erg-krylov-bogolyubov进行反证法。
2. 设 $x \in X$，设 $U$ 为一个非空开集。选取 $\psi \ge 0$，它不恒等于 $0$，且在 $U$ 外部恒为零。则 $A_n \psi(x) \to J(\psi) > 0$，因此 $f^k(x) \in U$ 对某个 $k$ 成立。每一个开集都与轨道相交。
3. 设 $\psi \ge 0$与$\psi(x_0) = 2c > 0$，且$U = \{\psi > c\}$。每条轨道都经过$U$，因此开集$f^{-j}(U)$覆盖$X$，由紧致性可知$j \le N$足够。则$\sum_{j \le N} \psi \circ f^j \ge c$，不变性给出$(N + 1) J(\psi) \ge c$。对于$x \mapsto x/2$，$x > 0$的轨道避开$(x, 1]$，且当$\psi$在$0$处消失时，有$J(\psi) = \psi(0) = 0$。
:::

::: solution exr:erg-weyl-torus
1. @thm:erg-weyl 的证明通过 $e_k(x) e_l(y)$ 的乘积得以延续。它们的组合在每个变量的周期连续函数中是稠密的（$1$），且 $[a, b) \times [c, d)$ 类的方框被夹在连续函数之间（@thm:sw-stone-weierstrass）。
2. $e^{2\pi i n (k\alpha + l\beta)}$在$n \le N$上的平均值，当$k\alpha + l\beta \notin \mathbb{Z}$时，根据几何级数，趋近于$0$；否则为$1$。
3. 若$k(\sqrt2 - 1) + l(\sqrt3 - 1) = m$，则$k\sqrt2 + l\sqrt3$为整数。平方得$2k^2 + 3l^2 + 2kl\sqrt6$，所以$kl = 0$，且由于$\sqrt2$和$\sqrt3$为无理数，故$k = l = 0$。因此轨道是等分布的，每个盒子都会出现轨道点，其索引可以任意大，且$(0, 0) \in \omega((0, 0))$。
:::

::: solution exr:erg-recurrence-proofs
1. 每一个$Y_m$均非空、闭合且不变，因此由紧致性可知$M = \bigcap_m Y_m$也具有这些性质。若$K \subsetneq M$非空、闭合且不变，则选取$x \in M \setminus K$及一个$U_m$，使其满足$x \in U_m$和$U_m \cap K = \emptyset$。那么$K \subseteq Y_{m-1}$避开$U_m$，因此$Y_m$避开$U_m$，这与$x \in M \subseteq Y_m$矛盾。
2. 集合$M \setminus \bigcup_{n \ge 0} f^{-n}(U)$是闭合且不变的，并且遗漏了$U \cap M \ne \emptyset$。由极小性可知它为空集。因此，开集$f^{-n}(U)$覆盖了紧集$M$，且有限多个即可。
3. 将第2部分应用于点$f^k(x) \in M$：存在满足$0 \le j \le N$的$f^{k + j}(x)$位于$U$中。
:::

::: solution exr:erg-weyl-paper
1. 韦伊用连续函数从上界和下界逼近区间指示函数，并进一步用三角多项式逼近这些连续函数，如同在@thm:erg-weyl(3)推导(1)的证明中一样。这些步骤相同，只是用黎曼积分的语言表述。
2. 设$u_n = e^{2\pi i k n^2 \alpha}$且$1 \le H \le N$。把$\sum_{n \le N} u_n$写成关于平移$u_{n + h}$（$0 \le h < H$）的平均值，再应用柯西-施瓦茨不等式，得
$$ \Bigl| \frac1N \sum_{n \le N} u_n \Bigr|^2 \le \frac{C}{H} + \frac{C}{H} \sum_{h = 1}^{H} \Bigl| \frac1N \sum_{n \le N} u_{n + h} \overline{u_n} \Bigr| + \frac{CH}{N} . $$
这里$u_{n + h} \overline{u_n} = e^{2\pi i k (2hn\alpha + h^2\alpha)}$，它在$n$上的平均值至多为$1/(N |\sin 2\pi h k \alpha|)$。固定$H$，令$N \to \infty$，则$H \to \infty$。
:::

::: solution exr:erg-birkhoff-paper
1. 伯克霍夫的周期运动是@exr:erg-recurrence-proofs第三部分中的均匀递归点。每一个这样的点都位于一个极小集合中，即其轨道闭包。@def:erg-recurrent提出的要求更弱：仅要求轨道在起点附近返回，且返回间隔无上界。
2. 只要可行，伯克霍夫就转为更小的闭不变集；基的可数性使这一过程终止。第1部分把同样的思想写成一个以基为索引的序列，而佐恩引理用极大元代替了这一做法。
:::
