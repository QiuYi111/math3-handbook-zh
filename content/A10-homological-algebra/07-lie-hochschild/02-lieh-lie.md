---
title: 李代数及其包络代数
---

## 李代数与模

一个在$k$上的李代数是向量空间$\mathfrak{g}$，配备一个双线性映射$[\ ,\ ]\colon \mathfrak{g} \times \mathfrak{g} \to \mathfrak{g}$，称为括号，使得$[x, x] = 0$和
$$ [[x, y], z] + [[y, z], x] + [[z, x], y] = 0 \qquad \text{for all } x, y, z \in \mathfrak{g} . $$ {#eq:lieh-jacobi}
这是*雅可比恒等式*。由$[x + y, x + y] = 0$可得$[y, x] = -[x, y]$。每一个结合代数$A$都是一个李代数，其括号为$[a, b] = ab - ba$。同态保持括号。一个理想是子空间$\mathfrak{a}$，满足$[\mathfrak{g}, \mathfrak{a}] \subseteq \mathfrak{a}$，然后$\mathfrak{g}/\mathfrak{a}$是一个李代数。当括号为$0$时，李代数称为阿贝尔代数。

一个$\mathfrak{g}$-模是带有双线性映射$\mathfrak{g} \times M \to M$的向量空间$M$，使得
$$ [x, y]m = x(ym) - y(xm) . $$ {#eq:lieh-module}
该模块在$xm = 0$对所有$x$和$m$成立时称为平凡模块。我们记$k$为维数为$1$的平凡模块。伴随模块是$\mathfrak{g}$，带有$x \cdot y = [x, y]$，此时@eq:lieh-module即为雅可比恒等式。若$M$和$N$是模块，则$\operatorname{Hom}_k(M, N)$是一个模块。
$$ (xf)(m) = x f(m) - f(xm) . $$ {#eq:lieh-hom-module}

::: example ex:lieh-examples (三个李代数)
1. 代数$\mathfrak{b}$以$x, y$为基，具有$[x, y] = y$。矩阵$E_{11}$和$E_{12}$具有这个括号。
2. 海森堡代数 $\mathfrak{h}$ 以基 $x, y, z$ 表示，包含 $[x, y] = z$ 和 $[x, z] = [y, z] = 0$。它是严格上三角矩阵的代数，包含 $3 \times 3$、$x = E_{12}$、$y = E_{23}$ 和 $z = E_{13}$。
3. 代数$\mathfrak{sl}_2$的$2 \times 2$矩阵，其迹为$0$，具有基$e = E_{12}$、$h = E_{11} - E_{22}$、$f = E_{21}$，其中
$$ [h, e] = 2e, \qquad [h, f] = -2f, \qquad [e, f] = h . $$ {#eq:lieh-sl2}
设$V(m)$为关于$u$和$v$的次数为$m$的齐次多项式空间。它是维数为$m + 1$的模，带有$e = u\,\partial_v$、$f = v\,\partial_u$和$h = u\,\partial_u - v\,\partial_v$。
:::

## 模块的环

$\mathfrak{g}$-模是环上的模。$\mathfrak{g}$的包代数是
$$ U(\mathfrak{g}) = T(\mathfrak{g})/J , $$ {#eq:lieh-enveloping}
其中$T(\mathfrak{g})$是张量代数（@def:talg-tensor-algebra），而$J$是由所有$x \otimes y - y \otimes x - [x, y]$生成的双边理想。

::: proposition prop:lieh-enveloping (普遍性质)
1. 设$A$为一个代数，$f\colon \mathfrak{g} \to A$为一个满足$f([x, y]) = f(x)f(y) - f(y)f(x)$的线性映射。则恰好存在一个代数同态$U(\mathfrak{g}) \to A$，将$x$的类映射到$f(x)$。
2. 一个$\mathfrak{g}$-模等同于一个左$U(\mathfrak{g})$-模，且同态是相同的。
:::

::: proof
1. 由@thm:talg-universal$f$可唯一延拓至一个同态$T(\mathfrak{g}) \to A$。它在$J$的生成元上是$0$的，因此在$J$上是$0$的。
2. 由@eq:lieh-module可知，向量空间$M$上的模结构是如同第1部分所述的映射$f$，且满足$A = \operatorname{End}_k(M)$。由于$\mathfrak{g}$生成$U(\mathfrak{g})$，线性映射与$\mathfrak{g}$可交换，当且仅当它与$U(\mathfrak{g})$可交换。
:::

::: lean prop:lieh-enveloping
:::

平凡模 $k$ 给出 *扩张* $\varepsilon\colon U(\mathfrak{g}) \to k$ 与 $\varepsilon(x) = 0$ 对于 $x \in \mathfrak{g}$。其核是左理想 $U(\mathfrak{g})\mathfrak{g}$，因为 $\mathfrak{g}$ 中元素与数 $1$ 的乘积张成 $U(\mathfrak{g})$。

关系$yx = xy - [x, y]$使每个产品按价格以更短的产品为代价排序。因此，有序产品构成一个张成集。下一个定理说明不存在其他关系。

::: theorem thm:lieh-pbw (庞加莱、布劳威尔与维特) {lean="none: the proof needs the Poincaré Birkhoff Witt theorem, which Mathlib does not have"}
设$x_1, \dots, x_n$是$\mathfrak{g}$的一个基。则$x_1^{a_1}x_2^{a_2} \cdots x_n^{a_n}$与$a_i \geq 0$的乘积是$U(\mathfrak{g})$的一个基。
:::

我们不证明这个定理。@sec:lieh-semisimple中说明了证明内容。特别地，$\mathfrak{g}$是$U(\mathfrak{g})$的一个子空间。对于$p \geq 0$，令$F_p$为至多$p$个$\mathfrak{g}$元素的乘积的张成空间，并定义$F_{-1} = 0$。具有$\sum a_i \leq p$的有序乘积构成$F_p$的一组基。在$F_p/F_{p-1}$中，因子的顺序无关紧要，因为$xy - yx \in F_1$。所以
$$ \bigoplus_{p \geq 0} F_p/F_{p-1} \cong k[x_1, \dots, x_n] $$ {#eq:lieh-graded}
作为带度的环。

::: example ex:lieh-casimir (一个可交换的元素)
设$k$的特征不同于$2$。在$U(\mathfrak{sl}_2)$中放入
$$ c = ef + fe + \tfrac12 h^2 = 2fe + h + \tfrac12 h^2 . $$ {#eq:lieh-casimir}
这是 $\mathfrak{sl}_2$ 的 *Casimir 元素*。映射 $u \mapsto [e, u]$ 是 $U(\mathfrak{sl}_2)$ 的导数，因此也是 $[e, c] = eh + he + \tfrac12(-2eh - 2he) = 0$。同样地，$[f, c] = -hf - fh + \tfrac12(2fh + 2hf) = 0$ 也是如此。$[h, ef] = 2ef - 2ef = 0$ 和 $[h, fe] = 0$ 也是如此。因此，$c$ 与所有 $U(\mathfrak{sl}_2)$ 可交换。
:::

::: check chk:lieh-lie
1. 证明在结合代数中，$[a, b] = ab - ba$满足雅可比恒等式。
2. 将$yx^2 \in U(\mathfrak{b})$以$x^iy^j$为基表示。
3. 证明维度为 $1$ 的模是一个在所有括号上满足 $0$ 的线性映射 $\lambda\colon \mathfrak{g} \to k$。哪些是维度为 $1$ 的 $\mathfrak{b}$ 的模，以及在 $2 \neq 0$ 条件下维度为 $\mathfrak{sl}_2$ 的 $k$ 的模？
:::
