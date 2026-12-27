---
title: 权重与闭子概形
---

## 由齐次理想定义的闭子概形

设 $I$ 是 $S_\bullet$ 的齐次理想，且设 $f$ 是次数为 $d \ge 1$ 的齐次元素。商 $S_\bullet/I$ 是分次的。局部化保持正合列，取次数 $0$ 的部分也保持正合列。因此
$$ (S_\bullet/I)_{(f)} = S_{(f)}/I_{(f)} , \qquad I_{(f)} = \{ a/f^m : m \ge 0, \ a \in I \cap S_{md} \} . $$ {#eq:prj-ideal-pieces}
这些同构与分数相容。所以得到映射 $\operatorname{Proj} S_\bullet/I \to \operatorname{Proj} S_\bullet$，它是 $D_+(f)$ 上 $\operatorname{Spec} S_{(f)}/I_{(f)} \to \operatorname{Spec} S_{(f)}$ 的闭浸入，像是 $V_+(I)$。我们说 $I$ *定义*了这个闭子概形。

::: example ex:prj-two-ideals (两个理想，同一个子概形)
在 $S_\bullet = k[x, y]$ 中设 $I = (x)$ 和 $J = (x^2, xy)$。则 $J \subsetneq I$，因为 $x \notin J$。在 $D_+(x)$ 上两者都包含 $x^2/x^2 = 1$，所以两个子概形在那里都是空的。在 $D_+(y)$ 上设 $u = x/y$。则 $I_{(y)} = (u)$，且 $J_{(y)} = (u^2, u) = (u)$。所以 $I$ 和 $J$ 定义了 $\mathbb{P}^1_k$ 的同一个子概形，即约化点 $(0 : 1)$。在平面 $\operatorname{Spec} k[x, y]$ 中，这两个理想定义不同的子概形。第二个在原点处多出一个切方向（@fig:prj-saturation），而这正是 $\operatorname{Proj}$ 略去的。
:::

::: figure fig:prj-saturation {fig=g13-prj-saturation width=0.95}
理想 $(x)$ 和 $(x^2, xy)$。左图和中图：平面的子概形只在原点处不同，其中第二个在原点多了一个幂零函数 $x$。右图：在 $\mathbb{P}^1$ 中，两者给出同一个约化点。
:::

## 带权重的坐标

设 $A$ 为一个环，设 $a_0, \dots, a_n \ge 1$ 为整数。**加权射影空间** $\mathbb{P}_A(a_0, \dots, a_n)$ 是 $\operatorname{Proj} A[x_0, \dots, x_n]$，其中 $\deg x_i = a_i$，且 $A$ 中元素的次数为 $0$。集合 $D_+(x_i)$ 覆盖它。在代数闭域 $k$ 上，它的 $k$-值点是那些非零向量，其中 $(x_0, \dots, x_n)$ 与 $(\lambda^{a_0}x_0, \dots, \lambda^{a_n}x_n)$ 当 $\lambda \in k^\times$ 时表示同一个点。我们不给出证明，也不使用这一点。

为了比较这样的空间，我们改变分次。对 $d \ge 1$，设 $S_\bullet^{(d)}$ 是分次环，其中 $S_{nd}$ 在次数 $n$。作为环，它是 $S_\bullet$ 中处于 $d$ 的倍数次数的部分。

::: proposition prop:prj-veronese (某一次数的倍数) {lean="none: the proof is long and is left to a later pass"}
对每个分次环 $S_\bullet$ 和每个 $d \ge 1$，映射 $\mathfrak{p} \mapsto \mathfrak{p} \cap S_\bullet^{(d)}$ 是 $S_0$ 上方案的同构 $\operatorname{Proj} S_\bullet \cong \operatorname{Proj} S_\bullet^{(d)}$。它把 $D_+(f)$ 映到 $D_+(f^d)$。
:::

::: proof
设 $f \in S_\bullet$ 是次数为 $e \ge 1$ 的齐次元素。则 $D_+(f) = D_+(f^d)$ 且 $S_f = S_{f^d}$，所以 $S_{(f)} = S_{(f^d)}$。$S_{(f^d)}$ 中的一个元素是 $a/f^{dm}$，其中 $a \in S_{dem}$，且 $a$ 和 $f^d$ 属于 $S_\bullet^{(d)}$。所以 $S_{(f^d)}$ 也是 $D_+(f^d) \subseteq \operatorname{Proj} S_\bullet^{(d)}$ 的环。对 $\mathfrak{p} \in D_+(f)$，分数 $a/f^{dm}$ 属于 $\mathfrak{p}S_f$ 当且仅当 $a \in \mathfrak{p} \cap S_\bullet^{(d)}$，所以在点集上同构映射是 $\mathfrak{p} \mapsto \mathfrak{p} \cap S_\bullet^{(d)}$。这些等式与分数相容，且 $f^dg^d = (fg)^d$，所以它们粘合成一个同构，其像是集合 $D_+(f^d)$ 的并。这个并就是整个 $\operatorname{Proj} S_\bullet^{(d)}$，因为对每个齐次元素 $g \in S_\bullet^{(d)}$ 都有 $D_+(g) = D_+(g^d)$。
:::

::: proposition prop:prj-weighted (带权重的平面是一个锥) {lean="none: the proof is long and is left to a later pass"}
设 $A$ 为一个环。加权射影空间 $\mathbb{P}_A(1, 1, 2)$ 在 $A$ 上同构于 $\mathbb{P}^3_A$ 中由 $xz - y^2$ 定义的闭子概形，其中 $x, y, z, w$ 是坐标。
:::

::: proof
设 $S_\bullet = A[u, v, w]$，其中次数为 $1, 1, 2$。满足 $i + j$ 为偶数的单项式 $u^iv^jw^l$ 是 $S_\bullet^{(2)}$ 在 $A$ 上的一组基。这样的单项式是元素 $u^2, uv, v^2, w$ 的乘积，而这些元素在 $S_\bullet^{(2)}$ 中的次数为 $1$。所以分次 $A$-代数同态
$$ \Phi : A[x, y, z, w] \to S_\bullet^{(2)} , \qquad x \mapsto u^2 , \quad y \mapsto uv , \quad z \mapsto v^2 , \quad w \mapsto w $$ {#eq:prj-weighted}
是满射，且 $xz - y^2$ 在其核中。模 $xz - y^2$ 后，每个多项式都是单项式 $x^az^bw^l$ 和 $x^ayz^bw^l$ 的线性组合。它们的像分别是 $u^{2a}v^{2b}w^l$ 和 $u^{2a + 1}v^{2b + 1}w^l$，这是两个不同的单项式。所以这种组合只在等于 $0$ 时才映到 $0$。核因此是 $(xz - y^2)$。结论由 @prop:prj-veronese 和 @eq:prj-ideal-pieces 得到。
:::

证明不需要对 $A$ 作任何假设。没有 $w$ 时，它表明 $\mathbb{P}^1_A$ 同构于 $\mathbb{P}^2_A$ 中的圆锥曲线 $xz = y^2$。有 $w$ 时，我们得到这个圆锥曲线上的锥（@fig:prj-weighted）。它的顶点 $u = v = 0$ 是 $\operatorname{Spec} A$ 的一份拷贝，在域上是单点。其余分片是平面：$D_+(u) = \operatorname{Spec} A[v/u, w/u^2]$，$D_+(v)$ 类似。顶点处的分片是 $\operatorname{Spec} A[u^2/w, uv/w, v^2/w]$。

::: figure fig:prj-weighted {fig=g13-prj-weighted width=0.95}
平面 $\mathbb{P}(1, 1, 2)$ 作为锥 $xz = y^2$。左图：这个平面中的曲线 $v = cu$ 都经过点 $u = v = 0$。右图：它们是锥上过顶点的直线。
:::

## 哪些理想定义了相同的子方案

从现在起，设 $S_\bullet$ 在 $S_0$ 上由有限多个次数为 $1$ 的元素 $x_0, \dots, x_n$ 生成。环 $S_0$ 任意。集合 $D_+(x_i)$ 覆盖 $\operatorname{Proj} S_\bullet$，我们记 $S_{(i)}$ 和 $I_{(i)}$ 分别为 $S_{(x_i)}$ 和 $I_{(x_i)}$。

::: definition def:prj-saturation (饱和化)
$S_\bullet$ 的齐次理想 $I$ 的**饱和化**是
$$ I^{\mathrm{sat}} = \{ a \in S_\bullet : S_+^N a \subseteq I \text{ for some } N \ge 0 \} . $$ {#eq:prj-saturation}
理想 $I$ 是*饱和的*，如果 $I = I^{\mathrm{sat}}$。
:::

::: lean def:prj-saturation
:::

它是一个理想，且 $I \subseteq I^{\mathrm{sat}}$。它是齐次的，因为 $S_+^N$ 由齐次元素 $b$ 生成，且 $ba \in I$ 对 $a$ 的每个部分 $a_m$ 推出 $ba_m \in I$。允许有 $0$ 次元素：在 $\mathbb{Z}[x_0, \dots, x_n]$ 中，理想 $(2x_0, \dots, 2x_n)$ 的饱和化是 $(2)$。我们有
$$ a \in I^{\mathrm{sat}} \iff \text{for each } i \text{ there is an } N \text{ with } x_i^Na \in I . $$ {#eq:prj-saturation-charts}
从左到右，这由定义即得。反过来，对所有$n + 1$个指标取同一个$N$。理想$S_+^{(n + 1)N}$由$x_i$中次数为$(n + 1)N$的单项式生成，而其中每个单项式都能被某个$x_i^N$整除。

::: theorem thm:prj-saturation (闭子概形与饱和理想) {lean="none: the proof is long and is left to a later pass"}
设$S_\bullet$在$S_0$上由有限多个次数为$1$的元素$x_0, \dots, x_n$生成。

1. $\operatorname{Proj} S_\bullet$的每个闭子概形都由一个齐次理想定义。
2. 两个齐次理想$I$和$J$定义相同的闭子方案当且仅当$I^{\mathrm{sat}} = J^{\mathrm{sat}}$。因此，$\operatorname{Proj} S_\bullet$的闭子方案对应于饱和齐次理想。
3. 若$I \cap S_m = J \cap S_m$对所有充分大的$m$成立，则$I$与$J$定义同一个子概形。若$S_0$是诺特环，则逆命题成立。
:::

::: proof
*分式。* 设$a \in S_m$。我们证明
$$ a/x_i^m \in I_{(i)} \iff x_i^Na \in I \text{ for some } N . $$ {#eq:prj-chart-test}
若$a/x_i^m = b/x_i^l$，其中$b \in I \cap S_l$，则对某个$r$有$x_i^r(x_i^la - x_i^mb) = 0$，故$x_i^{r + l}a \in I$。反之，$a/x_i^m = x_i^Na/x_i^{m + N}$。由@eq:prj-saturation-charts可知，对任意齐次理想$I$及任一$a \in S_m$，
$$ a \in I^{\mathrm{sat}} \iff a/x_i^m \in I_{(i)} \text{ for } i = 0, \dots, n . $$ {#eq:prj-sat-test}

*第2部分。* 子概形决定了各理想$I_{(i)}$（@thm:fpr-closed-affine），而由@eq:prj-sat-test可知，它们决定了$I^{\mathrm{sat}}$。反之，$I$和$I^{\mathrm{sat}}$定义同一个子概形。我们有$I_{(i)} \subseteq (I^{\mathrm{sat}})_{(i)}$，而@eq:prj-sat-test给出了另一个包含关系。特别地，$(I^{\mathrm{sat}})^{\mathrm{sat}} = I^{\mathrm{sat}}$。

*第1部分。* 设$Z$为一个闭子概形，$\mathfrak{a}_i \subseteq S_{(i)}$为$Z \cap D_+(x_i)$的理想。设$I$为各群的直和。
$$ I_m = \{ a \in S_m : a/x_i^m \in \mathfrak{a}_i \text{ for } i = 0, \dots, n \} . $$ {#eq:prj-ideal-of-z}
由$b \in S_l$有$ba/x_i^{l + m} = (b/x_i^l)(a/x_i^m)$，所以$I$是齐次理想。由构造$I_{(i)} \subseteq \mathfrak{a}_i$。我们证明等号成立。设$a/x_i^m \in \mathfrak{a}_i$，任取指标$j$。在$D_+(x_ix_j)$上，理想$\mathfrak{a}_i$和$\mathfrak{a}_j$生成同一个理想，即$Z$的理想，它包含$a/x_j^m = (a/x_i^m)(x_i/x_j)^m$。$D_+(x_ix_j)$的环是$S_{(j)}$，其中$x_i/x_j$可逆（@thm:prj-proj，第2部分）。因此存在$N_j$，使
$$ (x_i/x_j)^{N_j} \cdot a/x_j^m \in \mathfrak{a}_j . $$ {#eq:prj-extend}
设$N$为$n + 1$个数$N_j$中的最大者。则对所有$j$有$x_i^Na/x_j^{m + N} \in \mathfrak{a}_j$，故$x_i^Na \in I$，且$a/x_i^m \in I_{(i)}$。

*第3部分。* 设$I$与$J$在所有次数$m \ge N$上一致。则$S_+^NI \subseteq J$，因为左端的元素只含次数至少为$N$的部分，而这些部分属于$I$。故$I \subseteq J^{\mathrm{sat}}$，由对称性$I^{\mathrm{sat}} = J^{\mathrm{sat}}$。反过来，我们比较$I$与$I^{\mathrm{sat}}$。若$S_0$是诺特环，则$S_\bullet$也是，且$I^{\mathrm{sat}}$只有有限多个齐次生成元，次数至多为$r$。存在一个$N$，使$S_+^NI^{\mathrm{sat}} \subseteq I$。当$m \ge r + N$时，$I^{\mathrm{sat}}$中次数为$m$的元素是生成元与$S_+^N$中元素之积的和，所以它属于$I$。
:::

有限多个坐标图给出一个指数$N$，有限性正是用在这里。次数$1$也起作用。在$k[x, y]$中，取$\deg x = 1$和$\deg y = 2$，考虑理想$(x)$和$(x^2)$。在$D_+(x)$上，两者都包含$1$。$D_+(y)$的环是$k[x^2/y]$，两个理想在那里都给出$(x^2/y)$。所以它们定义同一个子概形。但两者都是饱和的，因为$y^Na \in (x^i)$蕴涵$a \in (x^i)$。元素$x$的次数是奇数，而任何以$y$的幂为分母的分式都看不出它来。

::: check chk:prj-examples
1. 求$(x^2, xy)$在$k[x, y, z]$中的饱和，所有变量的次数为$1$。与@ex:prj-two-ideals比较。
2. $A[x_0, \dots, x_n]$的哪些齐次理想定义$\mathbb{P}^n_A$的空子概形？
3. 设$\ell_1, \ell_2 \in k[x, y]$为互不成倍的线性形式。哪个饱和理想定义$\mathbb{P}^1_k$中由它们的两个零点构成的约化子概形？
4. 对$d \ge 1$，描述$\mathbb{P}_A(d, d, \dots, d)$。
:::
