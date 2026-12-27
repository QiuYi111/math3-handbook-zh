---
title: 标号树与映射
---

一棵有根树由根和根下面的几棵子树组成。同一个顶点下的子树不分先后。处理无标号树时，我们要用到多重集和级数$H(x^k)$（@thm:smb-rooted-trees）。有了标号，只用集合就够了，写出的方程也很简短。把这些树的根连成环，就能描述有限集到自身的所有映射。

## 带标号的有根树

设$\mathcal{T}$为顶点集是$[n]$（对某个$n \ge 1$）的有根树类。去掉这样一棵树的根。根的每个子结点成为一个子树的根，这些子树位于划分其余$n - 1$个标号得到的标号集上。因此，有根树就是根，即一个原子，连同一个有根树集合，如@fig:lbl-tree-equation所示。

::: figure fig:lbl-tree-equation {fig=d2-lbl-tree-equation width=0.85}
顶点集为$[9]$、根为顶部结点6的一棵有根树。它的三个子树分别位于标号集$\{1, 4, 8\}$、$\{2, 9\}$和$\{3, 5, 7\}$上，各用一种颜色。这棵树是根与由三个子树构成的集合的有标号乘积。
:::

::: theorem thm:lbl-tree-equation (树方程) {lean="none: needs labelled rooted trees and Lagrange inversion"}
设$t_n$是$[n]$上有根树的数目，并设$T(x) = \sum_{n \ge 1} t_n x^n/n!$。那么
$$ \mathcal{T} \cong \mathcal{Z} \star \operatorname{SET}(\mathcal{T}) , \qquad T(x) = x \exp T(x) , $$ {#eq:lbl-tree-equation}
而$T(x)$是唯一满足此方程且常数项为0的级数。此外$t_n = n^{n-1}$。
:::

::: proof
把一棵树映到它的根及其子树集合的映射是双射，因为根和子树能还原出这棵树。其逆映射把根与每棵子树的根相连。所以同构成立，而@thm:lbl-product和@thm:lbl-set-cycle给出了该方程。

设$S$是任意满足$s_0 = 0$和$S = x \exp S$的级数。$x \exp S$中$x^n$的系数是$\exp S$中$x^{n-1}$的系数，并且它只依赖于$s_1, \dots, s_{n-1}$。因此，该方程由先前的系数唯一确定$s_n$，并通过对$n$的归纳确定$S = T$。

对于计数，Cayley公式（@thm:cayley-formula）给出$n \ge 2$上$[n]$的$n^{n-2}$棵树。每棵树有$n$种根的选法，所以$t_n = n^{n-1}$，并且也有$t_1 = 1$。
:::

该方程确定$T$，所以它确定数$n^{n-1}$。迭代它得到$T = x + x^2 + \frac{3}{2} x^3 + \dots$，即$t_1, t_2, t_3 = 1, 2, 9$。第12章通过Lagrange反演从该方程读出$t_n = n^{n-1}$，这给出了Cayley公式的一个不用双射的证明。

以$[n]$为标签集的有根森林，是在$[n]$上划分出的一组有根树。根据@thm:lbl-set-cycle，它的级数为$\exp T(x)$，而@eq:lbl-tree-equation表明$\exp T(x) = T(x)/x$。因此，$[n]$上的有根森林数目等于$[n + 1]$上有根树的数目除以$n + 1$：
$$ \frac{(n + 1)^n}{n + 1} = (n + 1)^{n-1} . $$
一个直接双射是添加一个新顶点$n + 1$作为根，并将它连接到该森林各棵树的根。

## 映射

::: definition def:lbl-mapping (映射)
映射$[n]$的映射是一个函数$f \colon [n] \to [n]$。它的**函数图**是以$[n]$为顶点、对每个$i$都有一条从$i$到$f(i)$的有向边的有向图。点$i$是循环的，如果对某个$k \ge 1$有$f^k(i) = i$。
:::

::: lean def:lbl-mapping
:::

根据 D1 中函数的计数，有$[n]$个映射$n^n$。@fig:lbl-mapping画出了$[12]$上一个映射的函数图。每个顶点恰有一条弧从它出发。从点$i$出发沿弧前进：这些点$i, f(i), f^2(i), \dots$位于一个有限集合中，所以其中有两个点相等；从此时起，路径就在一个环上绕行。

::: figure fig:lbl-mapping {fig=d2-lbl-mapping width=0.9}
$[12]$上某个映射的函数图。它有两个连通分支。循环点 3、7、11 构成一个环，而循环点 5 是一个不动点。每个循环点都是一棵树的根，这棵树由最先到达该循环点的点组成。每棵树各有自己的颜色。弧指向环。
:::

::: theorem thm:lbl-mappings (映射) {lean="none: this library has only the number of mappings, not the decomposition and the series"}
设$\mathcal{M}$是该映射的类，其中$m_n = n^n$。那么$\mathcal{M} \cong \operatorname{SET}(\operatorname{CYC}(\mathcal{T}))$，并且
$$ M(x) = \sum_{n \ge 0} n^n \frac{x^n}{n!} = \frac{1}{1 - T(x)} . $$ {#eq:lbl-mappings}
如果映射的函数图作为无向图是连通的，就称它为连通映射。这类映射的级数为$\log \frac{1}{1 - T(x)}$。
:::

::: proof
设$f$是$[n]$上的一个映射，设$Z$是它的循环点集合。若$i \in Z$满足$f^k(i) = i$，则$f(i)$也是循环点，因为$f^k(f(i)) = f(i)$。所以$f$把$Z$映入$Z$。它是到$Z$上的满射，因为$i = f(f^{k-1}(i))$；而有限集合到自身的满射是置换。根据图中之前的说明，每个点$i$都能到达$Z$。设$r(i)$是从$i$出发的路径上遇到的第一个循环点。

对$c \in Z$，由满足$r(i) = c$的点$i$以及每个$i \ne c$从$i$到$f(i)$的弧，构成一棵以$c$为根的树。事实上，每个这样的$i \ne c$都有一条指向$c$的弧，并且从$i$出发的路径终止于$c$。因此，$f$给出$Z$上$f$的一组环；在这组环中，每个循环点都带有一棵有根树。反过来，这样一组带树的环可还原出$f$：把每个非根点送到其父点，把每个根送到其所在环上的下一个根。这两个映射互为逆映射。所以$\mathcal{M} \cong \operatorname{SET}(\operatorname{CYC}(\mathcal{T}))$，并且级数为$\exp \log \frac{1}{1 - T} = \frac{1}{1 - T}$。

函数图的每个连通分支都是一个环，环上每个点都带着一棵树。因此，连通映射类为$\operatorname{CYC}(\mathcal{T})$，其级数为$\log \frac{1}{1 - T}$。
:::

对$n = 3$，@eq:lbl-mappings给出$3! \, [x^3] (T + T^2 + T^3) = 6 \bigl( \frac32 + 2 + 1 \bigr) = 27 = 3^3$。当$n \le 5$时，$[n]$上的连通映射数目为$1, 3, 17, 142, 1569$。在`examples/D2/labelled`中，函数`Mappings`通过迭代$T \gets x \exp T$计算$T$，然后计算$1/(1 - T)$的系数。测试将这些系数与$n^n$在$n \le 11$时进行核对。

@thm:lbl-mappings中的结构是研究随机映射的基础，而随机映射也是[波拉德 rho 方法]{.idx}分解整数背后的依据。$[n]$上的随机映射平均约有$\sqrt{\pi n/2}$个循环点，第 11 章介绍了做这类估计的方法。

::: check chk:lbl-trees
1. 通过比较$x^4$的系数，从@eq:lbl-tree-equation计算$t_4$，并把它与$4^3$核对。
2. 对以一行记法给出且满足$f = (2, 3, 1, 1, 4, 6)$的$[6]$上映射$f$，求出它的循环点以及每个循环点对应的树。
3. 按树的棵数分类列出$[3]$上的有根森林，从而数出共有多少个。
:::
