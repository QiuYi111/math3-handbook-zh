---
title: 诱导表示
---

设$\sigma: H \to \mathrm{GL}(W)$是$H$的一个表示。A6、@def:hadj-induced-module构建了诱导模$\operatorname{Ind}_H^G W = \mathbb{C}[G] \otimes_{\mathbb{C}[H]} W$。本节写出其矩阵，然后不通过矩阵直接求出其特征标。

## 块矩阵

选取左陪集的代表元 $g_1, \dots, g_t$，使得 $H$ 和 $G = g_1H \cup \dots \cup g_tH$ 以及 $t = [G : H]$ 成立。A6 证明了
$$ \operatorname{Ind}_H^G W = \bigoplus_{i=1}^t g_i \otimes W, \qquad \dim \operatorname{Ind}_H^G W = [G : H]\dim W. $$
对于$g \in G$以及每一个$i$，写出$gg_i = g_jh$并带有$h \in H$。然后$g(g_i \otimes w) = g_j \otimes \sigma(h)w$。因此$g$将副本$g_i \otimes W$发送给副本$g_j \otimes W$，并在那里以$\sigma(h)$的方式作用。

选取$W$的一个基，将其在$t$个和项中重复使用。则$g$在$\operatorname{Ind}W$上的矩阵$\rho(g)$是一个$t \times t$块阵，每个块的大小为$\dim W$。设$\sigma^{\circ}$是定义在$G$上的函数，它在$H$上为$\sigma$，在$H$之外为零矩阵。元素$g_j^{-1}gg_i$属于$H$当且仅当$gg_iH = g_jH$。因此，第$j$行第$i$列的块是
$$ \rho(g)_{ji} = \sigma^{\circ}(g_j^{-1}gg_i). $$
每列方块中恰好有一个非零方块，每行也是如此。如果$\dim W = 1$，则$\rho(g)$是一个置换矩阵，其元素$1$被$\sigma$的值替代。

## 从$C_3$到$S_3$

将$H = C_3 = \langle r \rangle$代入$S_3$，并代入$r = (1\ 2\ 3)$，设$W$为具有$\sigma(r) = \omega$的直线，参考第5.1节的字符$\lambda$。取$g_1 = 1$和$g_2 = s = (1\ 2)$。由于$s^{-1}rs = r^2$，元素$r$将$g_1$映射到$g_1 \cdot r$，并将$s$映射到$s \cdot r^2$。元素$s$交换两个陪集。所以
$$ \rho(r) = \begin{pmatrix} \omega & 0 \\ 0 & \omega^2 \end{pmatrix}, \qquad \rho(s) = \begin{pmatrix} 0 & 1 \\ 1 & 0 \end{pmatrix}. $$
@fig:indr-blocks 显示了六个矩阵。它们的迹分别为 $2$ 在 $1$、$-1$ 在 $r$ 和 $r^2$，以及 $0$ 在三个反射中。这是平面的特征 $\chi = 2, 0, -1$。因此，诱导表示 $\operatorname{Ind}_{C_3}^{S_3}\lambda$ 是三角形的平面，且是不可约的。

::: figure fig:indr-blocks {fig=a8-indr-blocks width=0.95}
$\operatorname{Ind}_{C_3}^{S_3}\lambda$的六个矩阵，以$\lambda(r) = \omega$表示，在$1 \otimes 1$、$s \otimes 1$基下的形式。旋转得到对角矩阵，反射得到对角线元素为零的矩阵。带色的元素是对角块中非零的部分，每个矩阵下方的数字为其迹。
:::

## 诱导表示的特征

在$\rho(g)$的迹中，仅对角块有贡献。第$i$行第$i$列的块是$\sigma^{\circ}(g_i^{-1}gg_i)$。设$\psi$为$W$的特征，设$\psi^{\circ}$为$\psi$在$H$上的值，且在$0$之外的$H$上为零。则
$$ \chi_{\operatorname{Ind}W}(g) = \sum_{i=1}^t \psi^{\circ}(g_i^{-1}gg_i). $$
如果我们用$g_ih$替代$g_i$并代入$h \in H$，该项不会改变，因为$\psi^{\circ}(h^{-1}yh) = \psi^{\circ}(y)$对所有$y \in G$成立。因此我们可以对所有$G$求和，并除以$|H|$。结果对$H$上的每一类函数都有意义。

::: definition def:indr-induced-character (诱导类函数)
设$\psi$是定义在$H$上的类函数，设$\psi^{\circ}$是定义在$G$上的函数，在$H$上等于$\psi$，在$H$之外等于$0$。诱导出的类函数是
$$ \operatorname{Ind}_H^G \psi(g) = \frac{1}{|H|}\sum_{x \in G}\psi^{\circ}(x^{-1}gx). $$
如果$\psi$是$H$的一个特征，则称$\operatorname{Ind}_H^G\psi$为**诱导特征**。
:::

::: lean def:indr-induced-character
:::

::: theorem thm:indr-induced-character (诱导表示的特征) {lean="none: Mathlib has induced representations but not the formula for their characters, and the proof is left to a later pass"}
设$W$是$H$的表示，其特征标为$\psi$。

1. 表示式$\operatorname{Ind}_H^G W$具有特征$\operatorname{Ind}_H^G \psi$。
2. 对于每个类函数$\psi$在$H$上，$\operatorname{Ind}_H^G \psi$是$G$上的类函数，且$\operatorname{Ind}_H^G$是线性的。
3. 设$C$是$g$在$G$中的类。则
$$ \operatorname{Ind}_H^G \psi(g) = \frac{|G|}{|H|\,|C|}\sum_{h \in C \cap H}\psi(h). $$
特别地，$\operatorname{Ind}\psi(1) = [G : H]\psi(1)$，以及当$g$的任一共轭都不在$H$中时的$\operatorname{Ind}\psi(g) = 0$。
:::

::: proof
第一部分是上面的计算。对于第二部分，设 $y \in G$。代换 $x \mapsto yx$ 是 $G$ 的双射，所以
$$ \operatorname{Ind}\psi(ygy^{-1}) = \frac{1}{|H|}\sum_{x \in G}\psi^{\circ}(x^{-1}ygy^{-1}x) = \frac{1}{|H|}\sum_{x \in G}\psi^{\circ}((y^{-1}x)^{-1}g(y^{-1}x)) = \operatorname{Ind}\psi(g). $$
线性性由公式得出，因为$\psi \mapsto \psi^{\circ}$是线性的。

第3部分中，$G$通过共轭作用于$C$，$g$的稳定子是它的中心化子$C_G(g)$。由轨道-稳定子定理（A3，@thm:act-orbit-stabilizer），$|C_G(g)| = |G|/|C|$。映射$x \mapsto x^{-1}gx$将$G$映射到$C$，且每个值被取到$|C_G(g)|$次。所以
$$ \sum_{x \in G}\psi^{\circ}(x^{-1}gx) = \frac{|G|}{|C|}\sum_{c \in C}\psi^{\circ}(c) = \frac{|G|}{|C|}\sum_{h \in C \cap H}\psi(h). $$
除以$|H|$。在$g = 1$、$C = \{1\}$处，公式给出$|G|\psi(1)/|H|$。
:::

班级公式再次以不涉及矩阵的形式给出例子。在$r$处，班级是$C = \{r, r^2\}$，且$C \cap H = C$。因此$\operatorname{Ind}\lambda(r) = \frac{6}{3 \cdot 2}(\omega + \omega^2) = -1$。没有反射属于$H$，所以$\operatorname{Ind}\lambda$在反射下是$0$。

以第二个例子来说，设$H = C_2 = \{1, s\}$，设$\varepsilon$为其非平凡特征。类$s$有三个元素，其中只有$s$属于$H$。所以
$$ \operatorname{Ind}_{C_2}^{S_3}\varepsilon = 3, \ \tfrac{6}{2 \cdot 3}(-1), \ 0 = 3, -1, 0 = \operatorname{sgn} + \chi. $$
这里诱导特征是可约的。第5.3节说明了如何预测这一点。

## 计算诱导特征

班级公式需遍历$G$中的元素一次，以找出属于$H$的元素。包`examples/A8/induce`使用该公式，结合班级及第三章包`examples/A8/characters`的精确值。

::: algorithm alg:indr-induce (诱导特征)
$G$的类及其大小，一个子群$H$及其类，以及在$H$上的类函数$\psi$。输出：在$G$的类上的$\operatorname{Ind}_H^G\psi$。

1. 每类$G$从值$0$开始。
2. 对于每个位于$H$中的$x \in G$，将$\psi(x)$加到$G$中$x$类的值上。
3. 将每个数位$C$的数值乘以$|G|/(|H|\,|C|)$，并返回结果。
:::

```go file=examples/A8/induce/induce.go region=induce
ind := make([]characters.Cyc, len(cl.Rep))
for c := range ind {
    ind[c] = characters.Int(psi[0].M, 0)
}
for x, j := range in {
    if j >= 0 {
        ind[cl.Of[x]] = ind[cl.Of[x]].Add(psi[clH.Of[j]])
    }
}
g, h := len(cl.G.Elems), len(clH.G.Elems)
for c := range ind {
    ind[c] = ind[c].Scale(big.NewRat(int64(g), int64(h*cl.Size[c])))
}
return ind
```

这里`in[x]`是$H$中$x \in G$的指标，或在$x \notin H$时为$-1$。成本是一次遍历$G$。测试计算从$C_3$到$S_3$的特征以及第五节的特征。

## 分步归纳

::: proposition prop:indr-transitivity (分步归纳) {lean="none: Mathlib has induced representations but not the formula for their characters, and the proof is left to a later pass"}
设 $K \le H \le G$，且设 $\varphi$是定义在 $K$上的类函数。则 $\operatorname{Ind}_H^G\operatorname{Ind}_K^H\varphi = \operatorname{Ind}_K^G\varphi$。
:::

::: proof
设 $\varphi' = \operatorname{Ind}_K^H\varphi$。对于 $y \in G$，
$$ (\varphi')^{\circ}(y) = \frac{1}{|K|}\sum_{z \in H}\varphi^{\circ}(z^{-1}yz). $$
对于$y \in H$这是定义。对于$y \notin H$两边都是$0$，因为那时$z^{-1}yz \notin H$，所以$z^{-1}yz \notin K$。因此
$$ \operatorname{Ind}_H^G\varphi'(g) = \frac{1}{|H|\,|K|}\sum_{z \in H}\sum_{x \in G}\varphi^{\circ}((xz)^{-1}g(xz)). $$
对于每个固定的$z$，$x \mapsto xz$是$G$的一个双射。因此，内层求和对每个$|H|$个$z$的取值都是$\sum_{y \in G}\varphi^{\circ}(y^{-1}gy)$，结果为$\frac{1}{|K|}\sum_y \varphi^{\circ}(y^{-1}gy) = \operatorname{Ind}_K^G\varphi(g)$。
:::

模块也一致：$\mathbb{C}[G] \otimes_{\mathbb{C}[H]}(\mathbb{C}[H] \otimes_{\mathbb{C}[K]} W) \cong \mathbb{C}[G] \otimes_{\mathbb{C}[K]} W$（@exr:indr-transitivity-modules）。对于表示的特征，这也可由命题及@cor:chor-determines得出。

## 平凡特征

::: proposition prop:indr-induced-perm (诱导平凡特征) {lean="none: Mathlib has induced representations but not the formula for their characters, and the proof is left to a later pass"}
表示 $\operatorname{Ind}_H^G 1$是 $G$在集合 $G/H$（左陪集集合）上的置换表示。其特征在 $g$处取值为 $|\{xH : gxH = xH\}|$，即固定 $g$的陪集个数。
:::

::: proof
对于$W = \mathbb{C}$带有平凡作用的情况，$\sigma^{\circ}(g_j^{-1}gg_i)$是$1$当$gg_iH = g_jH$成立，否则为$0$。因此，$\rho(g)$是置换$g_iH \mapsto gg_iH$作用于陪集的矩阵。其迹等于固定陪集的个数。
:::

这是开头的例子。$\{1, (1\ 2)\}$的陪集是三角形的顶点，而$\operatorname{Ind}_{C_2}^{S_3}1$是$3, 1, 0$在$S_3$上的$\{1, 2, 3\}$。借助$H = \{1\}$，陪集就是$G$的元素，而$\operatorname{Ind}_1^G 1$是则则正则表示（@exr:indr-regular）。

::: check chk:indr-induced
1. 将$V_4 = \{1, (1\ 2)(3\ 4), (1\ 3)(2\ 4), (1\ 4)(2\ 3)\}$代入$S_4$。使用班级公式计算$\operatorname{Ind}_{V_4}^{S_4}1$在$S_4$的五个班级中的值。
2. 设$H$在$G$中是正规的。对$H$上的每一类函数$\psi$，有$\operatorname{Ind}_H^G\psi$在$H$外等于$0$。
3. 一个不可约特征度数为$5$能否从一个索引为$2$的子群诱导而来？
:::
