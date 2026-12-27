---
title: 在同调上的作用
---

对$g \geq 2$，在同调$H_1$上的作用仍给出整数矩阵，但会丢失一些信息。

::: lemma lem:mcgs-transvection (扭转在同调上的作用) {lean="none: not in Mathlib"}
设$a$是闭曲面$S_g$上的一条有向简单闭曲线，且$k \in \mathbb{Z}$。对每个$x \in H_1(S_g)$，
$$ (T_a^k)_*(x) = x + k\, (x \cdot a)\, a . $$ {#eq:mcgs-transvection}
:::

::: proof
设一条有向简单闭曲线表示$x$。在与$a$的每个交点处，扭转沿$a$加入$k$圈。若$a$从右向左穿过$x$，则该交点在$x \cdot a$中计为$+1$。随后一次左转沿$a$的方向进行，所以每圈加上$a$。在其他交点处则减去$a$。
:::

若将$a$换成$-a$，右边不变。在环面上它仍给出@eq:mcgs-torus-twists。

设$a_1, b_1, \dots, a_g, b_g$是$S_g$上如图@fig:mcgs-curves所示的有向曲线，满足$b_i \cdot a_i = 1$，且其余各对互不相交。它们的同调类构成$H_1(S_g) = \mathbb{Z}^{2g}$的一组基。保持定向的同胚保持形式$x \cdot y$。所以它的矩阵属于辛群$\mathrm{Sp}(2g, \mathbb{Z})$，即保持该形式的整数矩阵群。对$g = 1$，这个群就是$\mathrm{SL}(2, \mathbb{Z})$。

::: theorem thm:mcgs-symplectic (辛表示) {lean="none: not in Mathlib"}
同态$\operatorname{Mod}(S_g) \to \mathrm{Sp}(2g, \mathbb{Z})$，$f \mapsto f_*$，对每个$g \geq 1$都是满射。
:::

::: proof
对$u \in \mathbb{Z}^{2g}$，设$\tau_u(x) = x + (x \cdot u)u$。对辛群中的矩阵$M$，有$M\tau_uM^{-1} = \tau_{Mu}$。设$c_i$是图@fig:mcgs-chain中同调类为$b_i - b_{i+1}$的曲线，并设$\Gamma$由所有$\tau_{a_i}, \tau_{b_i}, \tau_{c_i}$生成。由@eq:mcgs-transvection可知$\Gamma$在像中。我们证明$\Gamma = \mathrm{Sp}(2g, \mathbb{Z})$。我们把向量写成若干对的列表$(p_i; q_i)$，每对表示$p_ia_i + q_ib_i$。

*第一步：若$u$的各分量没有公因数，则某个$\gamma \in \Gamma$满足$\gamma(u) = a_1$。* 映射$\tau_{a_i}, \tau_{b_i}$只作用在$i$这对上，方式是$\mathrm{SL}(2, \mathbb{Z})$。所以我们可以把每一对化成$(d; 0)$，其中$d \geq 0$是它的最大公因数。设相邻的两对$i, i + 1$为$(d; 0)$和$(d'; 0)$。则$x \cdot c_i = d' - d$，而$\tau_{c_i}$把它们变为$(d; d' - d)$和$(d'; d - d')$。两者的最大公因数都是$m = \gcd(d, d')$，于是我们得到$(m; 0), (m; 0)$，再得到$(m; 0), (0; m)$。此时$x \cdot c_i = -m$，而$\tau_{c_i}^{-1}$加上$m(b_i - b_{i+1})$。结果是$(m; m), (0; 0)$，再变为$(m; 0), (0; 0)$。我们对$i = g - 1, \dots, 1$依次这样做，就只剩第一对，它是$(1; 0)$。

所以，对所有这些向量$u$，都有$\tau_u = \gamma^{-1}\tau_{a_1}\gamma \in \Gamma$。

*第二步：辛群中的每个$M$都属于$\Gamma$。* 由第一步，可设$M(a_1) = a_1$。设$y = M(b_1)$。则$y \cdot a_1 = 1$，所以$y = b_1 + pa_1 + dv$，其中$v$是其余基向量的线性组合，且各分量没有公因数。向量$u = a_1 + v$满足$a_1 \cdot u = 0$和$y \cdot u = 1$。所以$\tau_u^{-d}$固定$a_1$，并把$y$映到$y - d(a_1 + v) = b_1 + (p - d)a_1$，而$\tau_{a_1}^{d - p}$把它映到$b_1$。因此可设$M$固定$a_1$和$b_1$。那么$M$保持其余基向量张成的子空间不变，并在其上为辛矩阵。我们在该子空间上重复这一论证。经过$g$轮后，就没有剩余的了。
:::

::: algorithm alg:mcgs-symplectic (扭转的矩阵)
**输入：** 亏格$g$。**输出：** 在基$a_1, b_1, \dots, a_g, b_g$下，Humphries 的$2g + 1$个扭转的矩阵。

对$b_1$、$b_2$、所有$a_i$和所有$b_i - b_{i+1}$中的每个类$c$，以及每个基向量$x$，计算列$x + (x \cdot c)c$。
:::

```go file=examples/G17/mapping_class/symplectic.go region=symplectic
// Dot returns the algebraic intersection number in the basis a_1, b_1, ..., a_g, b_g.
func Dot(x, y []int) int {
    s := 0
    for i := 0; i < len(x); i += 2 {
        s += x[i+1]*y[i] - x[i]*y[i+1]
    }
    return s
}

// Twist returns the matrix of the twist about a curve of the class c.
func Twist(c []int) [][]int {
    m := make([][]int, len(c))
    for i := range m {
        m[i] = make([]int, len(c))
    }
    for j := range c {
        e := make([]int, len(c))
        e[j] = 1
        k := Dot(e, c)
        for i := range c {
            m[i][j] = e[i] + k*c[i]
        }
    }
    return m
}
```

测试检查了$g = 2, 3$时的形式与关系。

::: definition def:mcgs-torelli (Torelli 群)
**Torelli群** $\mathcal{I}(S_g)$是$\operatorname{Mod}(S_g) \to \mathrm{Sp}(2g, \mathbb{Z})$的核。
:::

::: example ex:mcgs-torelli (托雷利群的元素)
对$g = 1$，由@thm:mcgs-torus可知 Torelli 群是平凡的。对$g \geq 2$，一条本质分离曲线$c$，例如图@fig:mcgs-curves中的$s$，其类为$0$。所以由@eq:mcgs-transvection得$T_c \in \mathcal{I}(S_g)$，且$T_c$的阶为无穷。对$g \geq 3$，两条不相交的分离曲线$a, b$分别不是本质的，但合起来分离曲面。适当定向后，它们有相同的类。所以$T_aT_b^{-1} \in \mathcal{I}(S_g)$，且由@cor:mcgs-twist-facts可知它不是$1$。
:::

Powell 在 Birman 的工作之后证明了这些元素生成 Torelli 群@powell1978。对$g \geq 3$，则由 Johnson 证明，只需考虑乘积$T_aT_b^{-1}$@johnson1979。

群$\mathrm{Sp}(2g, \mathbb{Z})$由@prop:wmet-integer-matrices可知是剩余有限的。因此可以用有限群区分 Torelli 群外的每个映射类。Grossman 证明这对所有类都成立：$\operatorname{Mod}(S_g)$是剩余有限的@grossman1974。该证明需要对$\pi_1(S_g)$中的共轭做更细致的研究。结合@thm:wmet-malcev可得$\operatorname{Mod}(S_g)$是 Hopf 群。

::: check chk:mcgs-homology
1. 写出$g = 2$时$T_{c_1}$的矩阵。
2. 设$a$和$b$互不相交且属于同一类。证明$T_a$和$T_b$在同调上作用相同。它们相等吗？
:::
