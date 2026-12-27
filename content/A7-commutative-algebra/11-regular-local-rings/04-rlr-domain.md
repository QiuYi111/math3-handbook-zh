---
title: 正则局部环是整环
标签：sec:rlr-domain
---

坐标轴$xy = 0$在原点处的局部环不是整环，其维数为$1$，嵌入维数为$2$。经过同一点的两个分支会带来一个额外的切方向。我们来证明这总是成立：正则局部环是整环，因此正则点处只能有一个分支经过。@prop:rlr-completion还会排除同一分量的两个分支。

## 用来作除法的元素

证明把$\mathfrak{m}$中的元素$x$除出来，并对维数归纳。若$x \notin \mathfrak{m}^2$，则商环$A/(x)$的嵌入维数减一。若$x$避开所有极小素理想，则它的维数也减一。我们需要两者同时成立。素理想躲避（@prop:kpit-avoidance）不能直接给出这一点，因为$\mathfrak{m}^2$不是素理想。

::: lemma lem:rlr-avoid (同时避开素理想和平方)
设$(A, \mathfrak{m}, k)$是局部环，$\mathfrak{m} \ne \mathfrak{m}^2$，且$\mathfrak{p}_1, \dots, \mathfrak{p}_r$是不同于$\mathfrak{m}$的素理想。则存在$x \in \mathfrak{m}$，它不在$\mathfrak{m}^2$中，也不在任何一个$\mathfrak{p}_i$中。
:::

::: proof
对每个包含在另一个中的$\mathfrak{p}_i$，我们可以把它去掉，所以假设这些素理想之间没有包含关系。取$y \in \mathfrak{m}$使$y \notin \mathfrak{m}^2$。给素理想编号，使$y \in \mathfrak{p}_i$当$i \le s$，$y \notin \mathfrak{p}_i$当$i > s$。令
$$ J = \mathfrak{m}^2 \cap \mathfrak{p}_{s+1} \cap \dots \cap \mathfrak{p}_r . $$
设$i \le s$。任何包含交集$J$的素理想，都包含$\mathfrak{m}^2$，或包含某个满足$j > s$的$\mathfrak{p}_j$。前者会推出$\mathfrak{m} \subseteq \mathfrak{p}_i$，后者已被排除。所以$J \not\subseteq \mathfrak{p}_i$。由@prop:kpit-avoidance，存在$z \in J$不在$\mathfrak{p}_1, \dots, \mathfrak{p}_s$中。当$s = 0$时，取$z = 0$。

令$x = y + z$。由于$z \in \mathfrak{m}^2$，有$x \notin \mathfrak{m}^2$。当$i \le s$时，有$y \in \mathfrak{p}_i$和$z \notin \mathfrak{p}_i$。当$i > s$时，有$z \in \mathfrak{p}_i$和$y \notin \mathfrak{p}_i$。两种情况下都有$x \notin \mathfrak{p}_i$。
:::

::: lean lem:rlr-avoid
:::

## 定理

::: theorem thm:rlr-domain (正则局部环是整环)
每个正则局部环都是整环。
:::

::: proof
我们对$d = \dim A$归纳：先除以一个合适的$x$，再用中山引理证明极小素理想为$0$。

设 $d = 0$。则 $\operatorname{edim} A = 0$，所以 $\mathfrak{m} = 0$且 $A$是一个域。

设$d \ge 1$。则$\operatorname{edim} A = d \ne 0$，因此$\mathfrak{m} \ne \mathfrak{m}^2$。环$A$只有有限多个极小素理想（@thm:prsp-components）。它们中没有$\mathfrak{m}$，否则$\mathfrak{m}$是唯一的素理想且$d = 0$。所以@lem:rlr-avoid给出$x \in \mathfrak{m}$，它在$\mathfrak{m}^2$之外，也在所有极小素理想之外。

令$B = A/(x)$。素理想$\mathfrak{p}$满足$\dim A/\mathfrak{p} = d$时，它极小，因此不包含$x$，由@prop:hsam-hypersurface得$\dim B = d - 1$。由@lem:rlr-cut也得$\operatorname{edim} B = d - 1$。所以$B$是正则局部环，由归纳法它是整环。因此$(x)$是$A$的素理想。

素理想$(x)$包含$A$的一个极小素理想$\mathfrak{p}$，且$x \notin \mathfrak{p}$。取$a \in \mathfrak{p}$。则存在$b \in A$使$a = xb$。因为$\mathfrak{p}$是素理想且$x \notin \mathfrak{p}$，所以$b \in \mathfrak{p}$。于是$\mathfrak{p} = x\mathfrak{p} \subseteq \mathfrak{m}\mathfrak{p}$，由中山引理（A6，@thm:jrad-nakayama）得$\mathfrak{p} = 0$。由于$0$是素理想，$A$是整环。
:::

::: lean thm:rlr-domain
:::

逆命题不成立：尖点在原点处的局部环是整环，但不是正则局部环。该定理有几何意义。如果一个代数簇的两个分支经过同一点，那么该点处的局部环有两个极小素理想，因此它不是正则局部环。

::: example ex:rlr-two-branches (结点（node）与坐标轴)
在原点处，坐标轴$xy = 0$有两个极小素理想$(x)$和$(y)$，因此局部环不是正则的。结点$y^2 = x^2 + x^3$更微妙。它的局部环是整环，因为$x^2(1 + x)$在$k(x)$中不是平方。在完备化中，当$\operatorname{char} k \ne 2$（@prop:acmp-hensel）时，$1 + x$有平方根$g$。此时有$(y - xg)(y + xg) = 0$，且两个因子都不是$0$，因为方程没有线性部分。所以两条分支出现了。
:::

::: check chk:rlr-domain
1. 在证明中，$x \notin \mathfrak{m}^2$出现在哪里，$x \notin \mathfrak{p}$又出现在哪里？
2. 设$A$为$k[x, y]/(x^2, xy)$在原点处的局部环。计算$\dim A$和$\operatorname{edim} A$。哪个元素表明$A$不是整环？
3. $k[x, y, z]/(xz, yz)$ 在原点处的局部环可以是正则的吗？
:::
