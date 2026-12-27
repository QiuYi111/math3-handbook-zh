---
title: 德恩扭转
---

::: definition def:mcgs-twist (德恩扭转)
设$a$是$S$中的一条曲线。选取从圆环$A$到$a$的一个邻域的同胚$\varphi$，它保持定向，并把$S^1 \times \{ \frac12 \}$映为$a$。**德恩扭转**$T_a$是这样一个映射的同伦类：它在该邻域上为$\varphi T \varphi^{-1}$，在外部为恒等映射，其中$T$来自@eq:mcgs-model-twist。
:::

你不需要给$a$指定方向：无论谁来到$a$，都向左转，绕一圈，然后继续前进（@fig:mcgs-twist）。用公式表示，$(\theta, t) \mapsto (-\theta, 1 - t)$保持定向，且与$T$可交换。同痕的曲线有相同的扭转。若$a$以至多一个标记点为边界，则$T_a = 1$由@lem:mcgs-alexander得出。

::: figure fig:mcgs-twist {fig=g17-mcgs-twist width=0.9}
(a) 曲线$c$的两股与$a$横截相交。(b)$T_a(c)$的各股。两者都在$a$处向左转，并绕圆环一周。
:::

对于$f \in \operatorname{Mod}(S)$，映射$f\varphi$描述了$f(a)$的一个邻域，因此$(f\varphi) T (f\varphi)^{-1} = f(\varphi T \varphi^{-1})f^{-1}$给出
$$ T_{f(a)} = f\, T_a\, f^{-1} . $$ {#eq:mcgs-conjugation}

::: example ex:mcgs-torus-twists (环面)
在$\mathbb{T}$上，曲线$b$向右延伸并与$a$相交。它向左转，因此沿$a$向上，于是$T_a(b) = a + b$。曲线$a$向上延伸并在$b$处向左转，与$b$的方向相反，所以$T_b(a) = a - b$。因此由@thm:mcgs-torus
$$ T_a = \begin{pmatrix} 1 & 1 \\ 0 & 1 \end{pmatrix}, \qquad T_b = \begin{pmatrix} 1 & 0 \\ -1 & 1 \end{pmatrix} . $$ {#eq:mcgs-torus-twists}
:::

::: proposition prop:mcgs-twist-formula (（无需修订）) {lean="none: not in Mathlib"}
设$a, b, c$为$S$和$k \in \mathbb{Z}$中的曲线。则
$$ i(T_a^k(c), b) \geq |k|\, i(a, b)\, i(a, c) - i(b, c), \qquad i(T_a^k(b), b) = |k|\, i(a, b)^2 . $$ {#eq:mcgs-twist-formula}
:::

::: proof
*计划。* 我们画出$T_a^k(c)$，并在万有覆盖中说明它与$b$在$a$附近的交点不能相互抵消。

*化简。* 若反转$S$的定向，则$T_a$变为$T_a^{-1}$，所以设$k \geq 1$（情形$k = 0$显然成立）。若$i(a, b) = 0$，把$b$移出$a$的圆环。则$T_a^k(b) = b$，两个结论都成立。若$i(a, c) = 0$，第一个结论成立。所以设三条曲线都非平凡，且$i(a, b), i(a, c) \geq 1$。由@lem:mcgs-tight-family可设它们两两紧致。若$c$与$b$同痕，取$c$为$b$的平行副本。

*图形。* 选取$a$的圆环，使其足够细，以至于$b$和$c$在纤维$\{ \theta \} \times [0, 1]$处穿过它，且$b \cap c$位于其外。设$e = T_a^k(c)$。在圆环中，$c$的每根纤维变成一条螺线，它与$b$的每根纤维相交于$k$个点。所以$e$和$b$有$N = k\, i(a, b)\, i(a, c)$个内部交点，而$c$和$b$的$i(b, c)$个交点作为外部交点。由于$T_a^k(a) = a$，曲线$e$和$a$是紧致的。

*提升。* $S'$的万有覆盖中，圆环的原像由互不相交的条带组成。由紧致性，$e$的提升$\tilde e$与$b$的提升$\tilde b$穿过每个条带及其两条边界线时，各至多相交一次。命题：若$x$和$y$是$\tilde e \cap \tilde b$沿$\tilde e$的相邻两点，则它们不可能同时是内部交点。

假设它们是这样。螺旋在条带内最多与一条纤维相交一次，因此$x$和$y$位于不同的条带中。设$D$为位于$\tilde e$的弧与$\tilde b$的弧之间、从$x$到$y$的弧所围成的区域。一个条带的边界线若穿过$D$，则会与这两条弧各相交一次。因此，这些线条将$D$分割成一个在$x$处的三角形、一个在$y$处的三角形，以及它们之间的正方形。在$x$处的三角形位于一条纤维与一条螺旋之间。由于$e$向左偏转，从$x$沿$\tilde e$出发的行进者其右侧是$D$。同样地，从$y$朝向$x$出发的行进者其右侧是$D$。但这位行进者方向相反，因此$D$在左侧，产生矛盾。

*计数。* 若$e$和$b$的两个交点提升为同一对$\tilde e, \tilde b$的交点，就把它们归为一类。由上述命题，每一类中内部交点至多比外部交点少一个。若一个覆叠变换$\neq 1$同时保持$\tilde e$和$\tilde b$，则该对的交点周期重复出现，此时每一类中内部交点至多与外部交点一样多。现在把$e$推过二边形，直到$e$和$b$紧致。每次推移消去同一类中的两个交点。最后，由@thm:mcgs-bigon的证明，每一类至多剩一个交点，而具有周期的类没有交点。每一类的奇偶性不变。所以一个原有$m$个内部交点和$n$个外部交点的类，至少剩下$m - n$个交点。所有类的总和为$i(e, b) \geq N - i(b, c)$。

对于$c$平行于$b$，这就是$i(e, b) \geq k\, i(a, b)^2$。图中恰好有那么多交叉点，因此等式成立。
:::

::: corollary cor:mcgs-twist-facts (相等且可交换的扭转) {lean="none: not in Mathlib"}
1. 若$a$非平凡，则$T_a$的阶为无穷。
2. 对于本质曲线$a, b$，$T_a = T_b$当且仅当$a$和$b$同痕。
3. $T_aT_b = T_bT_a$当且仅当$i(a, b) = 0$。
:::

::: proof
1. 若$a$是本质的，由@lem:mcgs-partner取$b$，使$i(a, b) \geq 1$成立。对$k \neq 0$，有$i(T_a^k(b), b) \neq 0 = i(b, b)$，所以$T_a^k \neq 1$。若$a$是边缘曲线，则没有曲线与它相交。然后把一个带一个洞的环面粘到$S$的每个边界圆上。$S$的映射可按恒等映射延拓到更大的曲面上，且在那里$a$是本质的。
2. 设$a, b$不同痕。若$i(a, b) \geq 1$，则$T_a(b) \neq b = T_b(b)$。若$i(a, b) = 0$，由@lem:mcgs-partner的第2部分取$c$。则$T_a(c) \neq c = T_b(c)$。
3. 若$i(a, b) = 0$，则这两个扭转位于不相交的圆环中，所以它们可交换。反之，设它们可交换且$i(a, b) \geq 1$，使两条曲线都是本质的。由@eq:mcgs-conjugation，关于$T_a(b)$的扭转是$T_aT_bT_a^{-1} = T_b$，所以由第2部分，$T_a(b)$与$b$同痕。但$i(T_a(b), b) = i(a, b)^2 \neq 0$。
:::

::: proposition prop:mcgs-braid-relation (辫关系) {lean="none: not in Mathlib"}
设 $i(a, b) = 1$。则 $T_aT_b(a) = b$ 和
$$ T_aT_bT_a = T_bT_aT_b . $$ {#eq:mcgs-braid-relation}
:::

::: proof
设$a$和$b$相交一次，且$b \cdot a = 1$。$a \cup b$的邻域$N$是一个带一个洞的环面，其内部是$\mathbb{T} \setminus \{ 0 \}$。所以由@prop:mcgs-torus-curves，$\mathbb{Z}^2$中的类在$N$中确定一条曲线，直到同痕。由@eq:mcgs-torus-twists，$T_b(a) = a - b$且$T_a(a - b) = a - (a + b) = -b$。所以$T_aT_b(a) = b$（@fig:mcgs-braid）。由@eq:mcgs-conjugation，$T_b = (T_aT_b)T_a(T_aT_b)^{-1}$，这正是所要的结论。
:::

::: figure fig:mcgs-braid {fig=g17-mcgs-braid width=1.0}
一个带一个洞的环面，画成四个角处带一个洞的正方形。(a) 曲线$a$和$b$。(b) 斜率为$-1$的像$T_b(a)$。(c) 曲线$T_aT_b(a)$，它是在相反方向上的$b$。
:::

在环面上，两边都是矩阵$\begin{pmatrix} 0 & 1 \\ -1 & 0 \end{pmatrix}$，且其平方为$-1$。所以在每个曲面上，$(T_aT_bT_a)^2$把$a$映为$a$并反转其方向。在$\operatorname{Mod}(\mathbb{T})$中，我们还得到$(T_aT_b)^6 = (T_aT_bT_a)^4 = 1$。

群$\pi_1(\mathbb{T} \setminus \{ 0 \})$以$a$和$b$为自由生成元。在同痕意义下，一条曲线是一个循环词，扭转变换会替换字母。在程序中，大写字母表示逆元。

::: algorithm alg:mcgs-twist (词上的扭转)
**输入：**$\mathbb{T} \setminus \{ 0 \}$中一条曲线的循环词$w$。**输出：**$T_a(w)$和$T_b(w)$这两个词。

1. 对$T_a$，把$b$替换为$ba$；对$T_b$，把$a$替换为$ab^{-1}$，逆字母则用逆词。
2. 消去互为逆的相邻字母，也消去最后一个字母与第一个字母。
:::

```go file=examples/G17/mapping_class/twist.go region=twist
// The images of the letters under the twists. A capital letter is the inverse of the small one.
var (
    TwistA = map[byte]string{'a': "a", 'A': "A", 'b': "ba", 'B': "AB"}
    TwistB = map[byte]string{'b': "b", 'B': "B", 'a': "aB", 'A': "bA"}
)

// Apply replaces each letter of the cyclic word w by its image and cancels.
func Apply(image map[byte]string, w string) string {
    out := Substitute(image, w)
    for len(out) > 1 && out[0] == out[len(out)-1]^32 {
        out = out[1 : len(out)-1]
    }
    return out
}

// Substitute does the same for a word that is not cyclic.
func Substitute(image map[byte]string, w string) string {
    var out []byte
    for i := range len(w) {
        for _, c := range []byte(image[w[i]]) {
            if n := len(out); n > 0 && out[n-1] == c^32 {
                out = out[:n-1]
            } else {
                out = append(out, c)
            }
        }
    }
    return string(out)
}
```

对一条曲线，约化循环词中的字母$b^{\pm1}$计数与$a$的交点，字母$a^{\pm1}$计数与$b$的交点。词$a$在$T_b^{-1}$下变为$ab$，在$T_aT_b^{-1}$下变为$aba$。下一步得到$ababaaba$，其类为$5a + 3b$。

::: check chk:mcgs-twists
1. 在环面上计算 $T_a^3(b)$ 和 $T_a^{-1}(b)$，并验证 @eq:mcgs-twist-formula。
2. 设$i(a, b) = 3$。$T_a^2(b)$和$b$至少有多少个交点？
:::
