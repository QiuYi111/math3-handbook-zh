---
title: 不变量及其导出函子
---

## 定义

设$G$为一个群。一个$G$-模是一个阿贝尔群$A$，$G$以自同构的形式作用在它上面。这等同于群环$\mathbb{Z}[G]$上的左模，其元素是有限和$\sum n_g g$。我们用$\operatorname{Hom}_G$和$\otimes_G$分别表示$\operatorname{Hom}_{\mathbb{Z}[G]}$和$\otimes_{\mathbb{Z}[G]}$。群$\mathbb{Z}$，其作用为$gn = n$，称为平凡模。同态$\varepsilon\colon \mathbb{Z}[G] \to \mathbb{Z}$，满足$\varepsilon(g) = 1$，称为增广映射。它的核$I_G$称为增广理想，满足$g \neq 1$的元素$g - 1$是$I_G$作为阿贝尔群的一组基。

一个$G$-模$A$有最大的子模和最大的商模，在其中每个$g \in G$都表现为恒等。它们分别是*不变量*和**余不变量**。
$$ A^G = \{ a \in A : ga = a \text{ for all } g \in G \} , \qquad A_G = A/I_GA . $$
一个$G$-模同态$\mathbb{Z} \to A$就是选取一个不变量，所以$A^G = \operatorname{Hom}_G(\mathbb{Z}, A)$。同样地，$A_G = \mathbb{Z} \otimes_G A$。因此$A \mapsto A^G$是左正合的，$A \mapsto A_G$是右正合的。

::: definition def:grco-cohomology (群上同调)
**群上同调**$H^n(G, A)$是$A \mapsto A^G$的$n$阶右导出函子在$G$-模范畴上在$A$处的值。
:::

::: lean def:grco-cohomology
:::

::: definition def:grco-homology (群同调)
**群同调**$H_n(G, A)$是$A \mapsto A_G$的$n$阶左导出函子在$A$处的值。
:::

::: lean def:grco-homology
:::

所以$H^0(G, A) = A^G$和$H_0(G, A) = A_G$，并且$G$-模的短正合序列给出两者的长正合序列。由@def:exto-ext和@def:exto-tor，
$$ H^n(G, A) = \operatorname{Ext}^n_{\mathbb{Z}[G]}(\mathbb{Z}, A) , \qquad H_n(G, A) = \operatorname{Tor}_n^{\mathbb{Z}[G]}(\mathbb{Z}, A) . $$ {#eq:grco-ext}
这不仅仅是一个新名称。Ext 和 Tor 可以用第一个变量的分解来计算（@thm:exto-ext-balance，@thm:exto-tor-balance）。设$P \to \mathbb{Z}$是投射$G$-模的一个分解。那么对每个$A$
$$ H^n(G, A) = H^n(\operatorname{Hom}_G(P, A)) , \qquad H_n(G, A) = H_n(P \otimes_G A) , $$ {#eq:grco-resolution}
其中$P$通过$pg = g^{-1}p$成为右模的复形。$\operatorname{Hom}_G(P, A)$的微分是$f \mapsto fd$。第 1 章的 Hom 复形在$n$次带有符号$(-1)^{n+1}$，但核与像相同。只有连接映射发生变化。本章中$\delta$是具有微分$f \mapsto fd$的复形的连接映射。在$n$次乘以$(-1)^{n(n+1)/2}$是到导出函子的同构，且保持$\delta$（@eq:exto-epsilon）。

## 标准分解

所有群都存在一个分解。设$F_n$是$G^{n+1}$上的自由阿贝尔群，$G$按$g(g_0, \dots, g_n) = (gg_0, \dots, gg_n)$作用。令
$$ d(g_0, \dots, g_n) = \sum_{i=0}^{n} (-1)^i (g_0, \dots, \widehat{g_i}, \dots, g_n) , $$ {#eq:grco-bar-homogeneous}
其中“帽子”表示该项被省略。设$\varepsilon\colon F_0 = \mathbb{Z}[G] \to \mathbb{Z}$为增广映射。我们也写作
$$ [g_1 | g_2 | \cdots | g_n] = (1, \ g_1, \ g_1g_2, \ \dots, \ g_1g_2 \cdots g_n) \in F_n . $$
这是从$1$出发、沿着箭头$g_1, g_2, \dots, g_n$走的路径，如@fig:grco-bar所示。

::: figure fig:grco-bar {fig=a10-grco-bar width=0.95}
元素$[g|h|k]$是一条由三个箭头构成的路径，其顶点为$1$、$g$、$gh$、$ghk$。微分每次省略一个顶点。第一个面从$g$开始，因此它是$g$倍于从$1$出发的路径。两个中间的面连接两个箭头，最后一个面则去掉一个箭头。
:::

::: theorem thm:grco-bar (标准分解)
复形$\cdots \to F_2 \to F_1 \to F_0 \to \mathbb{Z} \to 0$是正合的，且$F_n$是自由$G$-模，以所有$[g_1 | \cdots | g_n]$为基。在此基下
$$ d[g_1 | \cdots | g_n] = g_1[g_2 | \cdots | g_n] + \sum_{i=1}^{n-1} (-1)^i [g_1 | \cdots | g_ig_{i+1} | \cdots | g_n] + (-1)^n [g_1 | \cdots | g_{n-1}] . $$ {#eq:grco-bar}
:::

::: proof
在$dd(g_0, \dots, g_n)$中，去掉$i < j$后的元组出现两次。如果$g_i$在前，其符号为$(-1)^i(-1)^{j-1}$；如果$g_j$在前，其符号为$(-1)^j(-1)^i$。因此$dd = 0$。另外$\varepsilon d(g_0, g_1) = 1 - 1 = 0$。

用$h(1) = (1)$在$\mathbb{Z}$上、用$h(g_0, \dots, g_n) = (1, g_0, \dots, g_n)$在$F_n$上定义阿贝尔群的同态。在$dh(g_0, \dots, g_n)$中，项$i = 0$是$(g_0, \dots, g_n)$，其他项是$-hd(g_0, \dots, g_n)$，其中用$\varepsilon$代替了$n = 0$时的$d$。因此$dh + hd = 1$，且作为阿贝尔群的复形，它是可缩的。所以它是正合的。

群$G$置换$F_n$的基$G^{n+1}$，且每个轨道恰有一个首项为$1$的元组。每个这样的元组恰是某个$(g_1, \dots, g_n)$的$[g_1 | \cdots | g_n]$。所以这些元素是$\mathbb{Z}[G]$上的基。如果省略$[g_1 | \cdots | g_n]$中的项$1$，就得到$(g_1, g_1g_2, \dots) = g_1(1, g_2, g_2g_3, \dots)$。如果省略满足$0 < i < n$的项$g_1 \cdots g_i$，从它左邻到右邻的一步是$g_ig_{i+1}$。最后一项会把$g_n$一起带上。
:::

::: lean thm:grco-bar
:::

这就是**标准分解**，得名于记号中的竖线。一个$G$-模同态$F_n \to A$由它在基上的取值确定。所以$\operatorname{Hom}_G(F_n, A)$是所有函数$f\colon G^n \to A$构成的群$C^n(G, A)$，称为*上链*，而$H^n(G, A)$是如下复形的上同调，其
$$ (df)(g_1, \dots, g_{n+1}) = g_1f(g_2, \dots, g_{n+1}) + \sum_{i=1}^{n} (-1)^i f(\dots, g_ig_{i+1}, \dots) + (-1)^{n+1} f(g_1, \dots, g_n) . $$ {#eq:grco-cochain}
当一个余链在某个参数为$1$时取值为$0$，就称它是*标准化的*。标准化余链构成子复形，且具有相同的上同调（@exr:grco-normalized）。

::: algorithm alg:grco-cochains (小群的上同调)
输入：有限群$G$的乘法表，其在$A = \mathbb{Z}^r$或$A = \mathbb{F}_p^r$上作用的矩阵，以及一个次数$n$。输出：对$i \leq n$的$H^i(G, A)$。

1. 列出$i$个元素的元组，这些元素来自$G$且不同于$1$，用于$i \leq n + 1$。它们索引度数为$i$的归一化余链。
2. 按@eq:grco-cochain写出$d$在每个次数中的矩阵。省略每个参数为$1$的项。
3. 对复形取上同调：在$\mathbb{Z}$上按@alg:chcx-cohomology所述用史密斯标准形，在$\mathbb{F}_p$上用秩。
:::

第 2 步是程序中处理一个含$n + 1$项的元组`x`的部分。函数`add`把一个块乘以倍数加到`x`那一行，只在较短元组的列中操作；若某项为$1$，则不做任何事。表格`g`给出乘积，`m.Act`给出作用的矩阵。

```go file=examples/A10/grco/grco.go region=differential
add(row, x[1:], 1, m.Act[x[0]])
sign := int64(1)
for i := range n {
    sign = -sign
    y := append([]int(nil), x[:i]...)
    y = append(y, g[x[i]][x[i+1]])
    add(row, append(y, x[i+2:]...), sign, id)
}
add(row, x[:n], -sign, id)
```

这些矩阵有$(\lvert G \rvert - 1)^i r$行，所以这是处理小群和低次数的工具。下一节有更好的分解。

## 低次数

前三个微分是
$$ (da)(g) = ga - a , \qquad (df)(g, h) = gf(h) - f(gh) + f(g) , $$
$$ (df)(g, h, k) = gf(h, k) - f(gh, k) + f(g, hk) - f(g, h) . $$ {#eq:grco-low}
次数为$1$的上循环是一个函数$f\colon G \to A$，满足
$$ f(gh) = f(g) + gf(h) . $$ {#eq:grco-crossed}
它称为**交叉同态**。余边界$g \mapsto ga - a$是*主*交叉同态。如果$G$在$A$上的作用是平凡的，那么交叉同态就是同态，主交叉同态是$0$，并且$H^1(G, A) = \operatorname{Hom}(G, A)$。

::: lemma lem:grco-crossed (交叉同态与增广理想) {lean="none: the proof is long and is left to a later pass"}
公式$f(g) = \varphi(g - 1)$给出了$G$-模同态$\varphi\colon I_G \to A$与交叉同态$f\colon G \to A$之间的双射。
:::

::: proof
满足$g \neq 1$的元素$g - 1$是阿贝尔群$I_G$的一组基，而交叉同态满足$f(1) = f(1) + f(1)$，所以$f(1) = 0$。因此满足$f(1) = 0$的函数$f$对应于加法映射$\varphi$。有$h(g - 1) = (hg - 1) - (h - 1)$。所以$\varphi(h(g-1)) = h\varphi(g-1)$表明$f(hg) - f(h) = hf(g)$。
:::

一阶同调群在 A3 中已知。设$[G, G]$为换位子群，$G^{\mathrm{ab}} = G/[G, G]$为最大的阿贝尔商群。

::: proposition prop:grco-h1-homology (一阶同调群)
$H_1(G, \mathbb{Z}) \cong I_G/I_G^2 \cong G^{\mathrm{ab}}$，其中$g - 1$对应于$g$的类。
:::

::: proof
序列$0 \to I_G \to \mathbb{Z}[G] \to \mathbb{Z} \to 0$给出精确序列
$$ H_1(G, \mathbb{Z}[G]) \to H_1(G, \mathbb{Z}) \to (I_G)_G \to \mathbb{Z}[G]_G \to \mathbb{Z} \to 0 . $$
第一个群是$0$，因为$\mathbb{Z}[G]$是投射的。模$\mathbb{Z}[G]_G = \mathbb{Z}[G]/I_G$是$\mathbb{Z}$，所以最后的映射是同构。因此$H_1(G, \mathbb{Z}) \cong (I_G)_G = I_G/I_G^2$。

在$I_G/I_G^2$中有$gh - 1 = (g-1)(h-1) + (g-1) + (h-1) \equiv (g - 1) + (h - 1)$。所以$g \mapsto g - 1$是从$G$到一个阿贝尔群的同态，且它通过$G^{\mathrm{ab}}$分解。反过来，设$\psi\colon I_G \to G^{\mathrm{ab}}$是把$g - 1$映到$g$的类的加法映射。群$I_G^2$由乘积$(g-1)(h-1) = (gh - 1) - (g-1) - (h-1)$生成，$\psi$把它们映到$0$。这两个映射互为逆映射。
:::

::: lean prop:grco-h1-homology
:::

::: check chk:grco-definition
1. 设$G$有限。求$\mathbb{Z}[G]^G$和$\mathbb{Z}[G]_G$。当$G$无限时，有什么变化？
2. 设$f$为一个交叉同态。用$f(g)$表示$f(g^{-1})$和$f(g^2)$。
3. 次数为$2$的哪条上链是次数为$1$的常值上链$c$的$d$？
:::
