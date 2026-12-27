---
title: 练习
---

::: exercise exr:ytab-small-shapes {level=1}
列出形状为$(2, 2)$和$(3, 1, 1)$的标准表。将其个数与@thm:ytab-hook-length比较。
:::

::: exercise exr:ytab-hook-lengths {level=1}
求$(3, 3)$和$(4, 2, 1)$的钩长，并计算$f^{(3, 3)}$和$f^{(4, 2, 1)}$。
:::

::: exercise exr:ytab-polytabloid-21 {level=1}
设$t = 31|2$。将$e_t$写成表形的线性组合，再在基$e_{12|3}, e_{13|2}$下写出。
:::

::: exercise exr:ytab-kostka-four {level=1}
对$4$的所有划分$\lambda$和$\mu$，计算$K_{\lambda\mu}$。用杨规则分解每个$\xi^\mu$，并与@sec:symr-tables比较。
:::

::: exercise exr:ytab-lean-transpose {level=1 lean=true}
Mathlib 中将杨图表示为 `YoungDiagram`，其共轭为 `μ.transpose`，且引理 `YoungDiagram.transpose_transpose`指出 `μ.transpose.transpose = μ`。利用它来证明：两个具有相同共轭的杨图是相等的。

```lean
import Mathlib.Combinatorics.Young.YoungDiagram

example (μ ν : YoungDiagram) (h : μ.transpose = ν.transpose) : μ = ν := by
  sorry
```
:::

::: lean exr:ytab-lean-transpose
:::

::: exercise exr:ytab-n-cycle-mn {level=2}
用@thm:ytab-murnaghan-nakayama再证一次@prop:ytab-n-cycle。证明$\lambda$有大小为$n$的边条，当且仅当$\lambda$是钩形$(n - k, 1^k)$；并求出其高度。
:::

::: exercise exr:ytab-sum-squares-lattice {level=2}
设$\mu \vdash n$。利用@thm:ytab-branching和@thm:indr-frobenius-reciprocity，证明：在覆盖$\mu$的所有$\lambda \vdash n + 1$上有$\operatorname{Ind}_{S_n}^{S_{n + 1}}\chi^\mu = \sum_\lambda \chi^\lambda$成立。由此推出$\sum_\lambda f^\lambda = (n + 1)f^\mu$，再对$n$做归纳，由@sec:symr-lattice的递推关系得到@prop:ytab-sum-squares。
:::

::: exercise exr:ytab-standard-rep {level=2}
证明$S^{(n - 1, 1)}$的标准多重表就是$k = 2, \dots, n$时的$b_k = v_k - v_1$，记号见@sec:ytab-specht。求$n$-轮换$(1\ 2\ \cdots\ n)$在这个基下的矩阵，并验证它在$n$-轮换处的迹为$\chi^{(n - 1, 1)}$。
:::

::: exercise exr:ytab-straighten {level=2}
用Garnir关系把$e_{123|54}$化为标准形。证明$e_{123|54} = e_{123|45} - e_{134|25} + e_{135|24}$。
:::

::: exercise exr:ytab-conjugate {level=2}
用两种方法证明$f^{\lambda'} = f^\lambda$：把标准表沿对角线反射；利用@thm:ytab-hook-length。说明为什么这与@prop:symr-conjugate的$\chi^{\lambda'} = \varepsilon\chi^\lambda$一致。
:::

::: exercise exr:ytab-dominance-tabloids {level=2}
1. 设$t$是形状为$(2, 1)$的表，其两行分别为$1\ 3$和$2$。取$k = 2$和$l = 3$，应用@lem:ytab-dominance-tabloids的第1部分，并验证关于数$m_{ir}$的断言。
2. 证明：要使@lem:ytab-dominance-tabloids的第2部分成立，$t$必须是标准表。找出一个形状为$(2, 1)$的表$t$，使$q \in C_t$成立且满足$\{qt\} \triangleright \{t\}$。
:::

::: exercise exr:ytab-hooks-ten {level=2 compute=true}
使用@alg:ytab-hook计算$f^\lambda$的$42$种划分$\lambda$的$10$。验证$\sum_\lambda (f^\lambda)^2 = 10!$，并找出最大的$f^\lambda$。
:::

::: exercise exr:ytab-submodule-field {level=3}
在二元域$\mathbb{F}_2$上，按本章的定义构造$M^\lambda$、$e_t$和$S^\lambda$，其中的双线性形式使各表形构成标准正交基。取$n = 2$和$\lambda = (1, 1)$。

1. 证明 $S^{(1, 1)} \subseteq (S^{(1, 1)})^\perp$。
2. 证明：$S^{(1, 1)}$在$M^{(1, 1)}$中没有子模补。
3. 证明@thm:ytab-irreducible中的哪一步失败了？
:::

::: exercise exr:ytab-branching-young {level=3}
由杨规则证明分支规则。设$\mu \vdash n - 1$，并设$(\mu, 1)$是在$\mu$上加一个部分$1$得到的。

1. 证明：对$\lambda$所覆盖的每个$\nu$，$K_{\lambda(\mu, 1)} = \sum_\nu K_{\nu\mu}$成立。提示：最大数在哪里？
2. 利用@prop:indr-transitivity证明$\xi^{(\mu, 1)} = \operatorname{Ind}_{S_{n - 1}}^{S_n}\xi^\mu$。
3. 对覆盖$\nu$的每个$\lambda$推出$\operatorname{Ind}\chi^\nu = \sum_\lambda \chi^\lambda$，再推出@thm:ytab-branching。
:::

::: exercise exr:ytab-hook-frobenius {level=3}
设$\lambda$有$k$个部分，令$l_i = \lambda_i + k - i$。证明：第$i$行的钩长是数$1, \dots, l_i$中去掉所有$l_i - l_j$（其中$j > i$）后剩下的数。由此推出
$$ f^\lambda = \frac{n!}{l_1! \cdots l_k!}\prod_{i < j}(l_i - l_j) . $$
:::

::: exercise exr:ytab-basis-count {level=3}
用格给出@prop:ytab-sum-squares的另一种证明。设$U$和$D$是线性映射，作用在以所有满足$U\mu = \sum_{\lambda \text{ covers } \mu}\lambda$和$D\lambda = \sum_{\lambda \text{ covers } \mu}\mu$的划分为基的空间上。

1. 证明：每个杨图可添加的方格数比可移去的方格数多一个。由此推出$DU - UD = 1$。
2. 证明$U^n\emptyset = \sum_{\lambda \vdash n} f^\lambda\lambda$和$D^nU^n\emptyset = n!\,\emptyset$。
3. 由此推出$\sum_\lambda (f^\lambda)^2 = n!$。再证明：若结合@cor:chor-sum-squares，@thm:ytab-standard-basis的线性无关部分可推出张成部分。
:::

::: exercise exr:ytab-mn-proof {level=4 source=sagan2001}
证明@thm:ytab-murnaghan-nakayama。设$\lambda$至多有$k$个部分，令$l_i = \lambda_i + k - i$，并设$L = \{l_1, \dots, l_k\}$。

1. 证明：$\lambda$中大小为$r$的边条对应于满足$l - r \ge 0$和$l - r \notin L$的$l \in L$。去掉该边条会把$l$换成$l - r$，而高度等于$L$中位于$l - r$与$l$之间的元素个数。
2. 利用@exr:symr-frobenius-formula和Frobenius的等式$\omega_\lambda = \chi^\lambda$，证明：$\chi^\lambda$在循环类型$\rho$处的值是$x_1^{l_1} \cdots x_k^{l_k}$在$\prod_{i < j}(x_i - x_j)\prod_m (x_1^{\rho_m} + \dots + x_k^{\rho_m})$中的系数。
3. 最后乘以$x_1^{\rho_1} + \dots + x_k^{\rho_1}$，并利用第1部分推出该规则。
:::

::: exercise exr:ytab-jucys-murphy {level=4 source=okounkovvershik1996}
对$k = 2, \dots, n$，Jucys–Murphy元为$\mathbb{C}[S_n]$中的$X_k = \sum_{i < k}(i\ k)$。方格$(i, j)$的内容为$j - i$。

1. 证明：各$X_k$两两可交换；$T_k = X_2 + \dots + X_k$是$S_k$中所有对换之和，并且它在$\mathbb{C}[S_k]$中是中心元。
2. 设$t$是标准表。证明：对换$\tau$下$e_{\tau t}$中$\{t\}$的系数，当$\tau$交换$t$中同一行的两个数时为$1$，在同一列时为$-1$，否则为$0$。由此推出：$T_n$在$S^\lambda$上的作用等于$\lambda$各格内容之和。
3. 分支规则通过限制到$S_{n - 1}, S_{n - 2}, \dots, S_1$，把$S^\lambda$分解为若干一维直和项，每个标准表$t$对应一项。证明：$X_k$在$t$对应的一维直和项上的作用等于$k$所在方格的内容。
:::
