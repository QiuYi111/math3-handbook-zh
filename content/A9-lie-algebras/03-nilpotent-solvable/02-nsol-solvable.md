---
title: 可解李代数
---

对于李代数$L$的子空间$A$和$B$，$[A, B]$是由$a \in A$与$b \in B$的所有括号$[a, b]$张成的空间。因此$[L, L]$就是第1章中的导出代数。若$I$和$J$是$L$的理想，则$[I, J]$也是理想。事实上，对$x \in L$、$a \in I$和$b \in J$，雅可比恒等式给出$[x, [a, b]] = [[x, a], b] + [a, [x, b]]$，且两项都属于$[I, J]$。

::: definition def:nsol-derived-series (李代数的导出级数)
设$L$为一个李代数。令$L^{(0)} = L$和$L^{(i+1)} = [L^{(i)}, L^{(i)}]$表示$i \ge 0$。链$L = L^{(0)} \supseteq L^{(1)} \supseteq L^{(2)} \supseteq \dots$是李代数$L$的**导出级数**。
:::

::: lean def:nsol-derived-series
:::

由上文的说明并对$i$归纳，每个$L^{(i)}$都是$L$的理想。因为$L^{(1)} \subseteq L$，这串子代数逐级下降；若$L^{(i)} \subseteq L^{(i-1)}$，则$L^{(i+1)} = [L^{(i)}, L^{(i)}] \subseteq [L^{(i-1)}, L^{(i-1)}] = L^{(i)}$。另外，对所有$i$和$j$，由对$j$的归纳，有$(L^{(i)})^{(j)} = L^{(i + j)}$。它与A3中群的导出列（@def:solv-derived-series）相同。@fig:nsol-derived-b3展示了$\mathfrak{b}_3$从@ex:nsol-b3-derived出发的导出列，并用括号标出每一项由什么生成。

::: figure fig:nsol-derived-b3 {fig=a9-nsol-derived-b3 width=0.9}
$\mathfrak{b}_3$的导出列，维数依次为$6$、$3$、$1$和$0$。每行列出一项的基，每个向量画一个方框。箭头标出生成下一项基的括号：$[E_{11}, E_{12}] = E_{12}$、$[E_{22}, E_{23}] = E_{23}$和$[E_{12}, E_{23}] = E_{13}$。
:::

::: definition def:nsol-solvable (可解李代数)
如果一个李代数$L$对某个$n \ge 0$满足$L^{(n)} = 0$，就称它为**可解李代数**。
:::

::: lean def:nsol-solvable
:::

在A3中，当一个群具有阿贝尔因子的子正规列时（@def:solv-solvable），该群是可解群，且@prop:solv-derived-criterion将这一点与导出列联系起来。这里同样成立：$L$可解当且仅当它有一个子代数链$L = L_0 \supseteq \dots \supseteq L_n = 0$，每个子代数都是前一个的理想，且满足$[L_i, L_i] \subseteq L_{i+1}$。事实上$L^{(i)} \subseteq L_i$由归纳法可知，而导出列正是这样的一个链。

::: example ex:nsol-solvable-examples (可解与不可解)
1. 阿贝尔李代数满足$L^{(1)} = 0$，因此是可解的。
2. 在$\mathfrak{b}_n$中，正如@sec:nsol-opening所示，每个括号里对角线上的部分都会抵消，因此$L^{(1)} \subseteq N_1$。由层级规则，若$L^{(i)} \subseteq N_a$则$L^{(i+1)} \subseteq N_{2a}$。所以对$i \ge 1$有$L^{(i)} \subseteq N_{2^{i-1}}$，而当$a \ge n$时$N_a = 0$成立。因此$\mathfrak{b}_n$可解，它的子代数$\mathfrak{n}_n$也可解。
3. 第一章求得了维数为$2$的李代数，基为$x, y$和$[x, y] = y$。在这里，$L^{(1)} = k y$，$L^{(2)} = [ky, ky] = 0$，所以$L$可解。
4. 设$k$的特征不是$2$。在$\mathfrak{sl}_2$中，$[h, e] = 2e$，$[h, f] = -2f$，$[e, f] = h$，所以$[\mathfrak{sl}_2, \mathfrak{sl}_2]$包含$e$、$f$和$h$。于是对所有$i$都有$L^{(i)} = \mathfrak{sl}_2$，因此$\mathfrak{sl}_2$不可解。
5. 由第一章，$[\mathfrak{gl}_2, \mathfrak{gl}_2] = \mathfrak{sl}_2$。因此$\mathfrak{gl}_2$的导出列是$\mathfrak{gl}_2, \mathfrak{sl}_2, \mathfrak{sl}_2, \dots$；当特征不是$2$时，$\mathfrak{gl}_2$不可解。
:::

括号是双线性的，所以$[A, A]$由$A$的基向量之间的括号张成。

::: algorithm alg:nsol-derived-series (矩阵李代数的导出级数)
输入：矩阵$x_1, \dots, x_m$位于$\mathfrak{gl}_n(\mathbb{Q})$中，它们的张成空间$L$是一个李代数。输出：$L^{(0)}, L^{(1)}, \dots$的维数，直到第一个为$0$或等于前一项的项为止。

1. 把$x_j$看成$n^2$维向量，做行化简，保留$L$的一个基$B$。
2. 对$B$中的所有数对$b, b'$取括号$[b, b']$，再将它们行化简得到$[L^{(i)}, L^{(i)}]$的一个基$B'$，其中$B$是$L^{(i)}$的一个基。
3. 记录$|B'|$。若$B'$为空或$|B'| = |B|$，就停止。否则把$B$换成$B'$，再回到第2步。
:::

第3步中维数相等就说明两项相等，因为$L^{(i+1)} \subseteq L^{(i)}$。这时导出列停在一个非零项上，所以$L$不可解。

```go file=examples/A9/series/series.go region=derived-series
cur := Basis(ls)
dims := []int{len(cur)}
for len(cur) > 0 {
    next := BracketSpace(cur, cur) // L^(i+1) = [L^(i), L^(i)]
    dims = append(dims, len(next))
    if len(next) == len(cur) {
        break // L^(i+1) = L^(i)
    }
    cur = next
}
```

测试在$\mathfrak{b}_n$上运行$n = 2, \dots, 6$，并在$\mathfrak{sl}_2$上运行。

下面的结果仿照A3中的@thm:solv-closure。

::: proposition prop:nsol-solvable-closed (子代数、商与扩张)
设$L$是一个李代数。

1. 若$L$可解，则$L$的每一个子代数均可解。
2. 若$L$可解，且$\varphi \colon L \to M$是李代数同态，则$\varphi(L)$可解。特别地，每个商$L/I$都可解。
3. 如果$I$是$L$的理想，且$I$与$L/I$均可解，则$L$可解。
4. 如果$I$和$J$是$L$的可解理想，则$I + J$是$L$的可解理想。
:::

::: proof
1. 设$K$为一个子代数。则$K^{(0)} \subseteq L^{(0)}$，若$K^{(i)} \subseteq L^{(i)}$则$K^{(i+1)} \subseteq [L^{(i)}, L^{(i)}] = L^{(i+1)}$。所以$K^{(n)} \subseteq L^{(n)} = 0$。
2. 因为$\varphi[a, b] = [\varphi a, \varphi b]$，且$\varphi$是线性的，所以对子空间$A$和$B$有$\varphi([A, B]) = [\varphi A, \varphi B]$。由归纳，$\varphi(L)^{(i)} = \varphi(L^{(i)})$；当$i = n$时，它就是$0$。商空间$L/I$是映射$x \mapsto x + I$的像。
3. 设$\pi \colon L \to L/I$为商映射，设$(L/I)^{(n)} = 0$和$I^{(m)} = 0$。由第2部分可知$\pi(L^{(n)}) = (L/I)^{(n)} = 0$，因此$L^{(n)} \subseteq I$。由子代数$L^{(n)}$在$I$中的第1部分可知$L^{(n + m)} = (L^{(n)})^{(m)} \subseteq I^{(m)} = 0$。
4. 和$I + J$是理想，因为$[x, a + b] = [x, a] + [x, b]$。由第1章的的同构定理，$(I + J)/J$同构于$I/(I \cap J)$，而后者由第2部分可知是可解的。另外，$J$是$I + J$的可解理想。所以，由第3部分可知$I + J$是可解的。
:::

::: lean prop:nsol-solvable-closed
:::

::: pitfall
第4部分需要理想。在$\mathfrak{sl}_2$中，两条直线$k e$和$k f$都是阿贝尔子代数，因此都可解。但包含$e$和$f$的子代数也包含$h = [e, f]$，所以包含这两条直线的最小子代数是$\mathfrak{sl}_2$，它不可解。
:::

::: proposition prop:nsol-radical (根基)
设$L$是有限维李代数。则$L$有一个可解理想，它包含$L$的每个可解理想，并且这样的理想只有一个。
:::

::: proof
理想$0$可解，所以可解理想是存在的。由于$L$的维数有限，可以取一个维数最大的可解理想$R$。任取一个可解理想$S$。由@prop:nsol-solvable-closed的第4部分，$R + S$可解理想。它包含$R$，且维数不超过$\dim R$，所以$R + S = R$，从而$S \subseteq R$。若$R'$也有同样的性质，则$R \subseteq R'$，并且$R' \subseteq R$。
:::

::: lean prop:nsol-radical
:::

::: definition def:nsol-radical (李代数的根)
@prop:nsol-radical中提到的理想称为**李代数的根基**$L$，记作$\operatorname{Rad} L$。
:::

::: lean def:nsol-radical
:::

若$L$可解，则$\operatorname{Rad} L = L$，$\mathfrak{b}_n$也一样。设$k$的特征不是$2$。第一章表明，$\mathfrak{sl}_2$的理想只有$0$和$\mathfrak{sl}_2$。第二个不可解，因此$\operatorname{Rad} \mathfrak{sl}_2 = 0$。

::: check chk:nsol-solvable
1. 在以$x, y$和$[x, y] = y$为基的李代数中，直线$k x$是理想吗？$k y$呢？
2. 设$L$可解，$I$是理想。@prop:nsol-solvable-closed中的哪一部分说明$I$可解？
3. 求 $\operatorname{Rad} \mathfrak{b}_2$ 和 $\operatorname{Rad} \mathfrak{n}_3$。
:::
