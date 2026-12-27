---
title: 张量积
---

## 张量积的权重

由@prop:lalg-new-modules可知，两个模的张量积是一个模，其中$z(v \otimes w) = zv \otimes w + v \otimes zw$对应$z \in \mathfrak{sl}_2$。若$hv = \lambda v$且$hw = \mu w$，则
$$ h(v \otimes w) = (\lambda + \mu)\, v \otimes w . $$ {#eq:sltw-tensor-weight}
权重相加。在$V(m) \otimes V(n)$中，设$v_0, \dots, v_m$和$w_0, \dots, w_n$为标准基。向量$v_i \otimes w_j$构成一组权重向量，向量$v_i \otimes w_j$的权重是$m - 2i + n - 2j$。在一个有$i$行、$j$列的网格中，当$i + j$为常数时，权重保持不变（@fig:sltw-tensor-grid）。

::: figure fig:sltw-tensor-grid {fig=a9-sltw-tensor-grid width=0.85}
$V(3) \otimes V(2)$的权重。第$i$行第$j$列的单元格包含权重$5 - 2(i + j)$的$v_i \otimes w_j$。连接相同权重的单元格。权重$5, 3, 1, -1, -3, -5$的重数为$1, 2, 3, 3, 2, 1$，点显示如图所示。
:::

由@prop:sltw-complete-reducibility可知，该模是不可约模的直和。从图示及@eq:sltw-multiplicity可得出$a_5 = 1$、$a_3 = 2 - 1 = 1$和$a_1 = 3 - 2 = 1$。因此$V(3) \otimes V(2) = V(5) \oplus V(3) \oplus V(1)$成立，其维数为$12 = 6 + 4 + 2$。此处我们用$=$表示模之间的同构，此类公式中通常如此表示。

::: theorem thm:sltw-clebsch-gordan (Clebsch-Gordan 公式）{lean="none: needs tensor products of the modules V(m) and complete reducibility, which Mathlib does not have for sl2"}
设$m \ge n \ge 0$为整数。作为$\mathfrak{sl}_2(\mathbb{C})$上的模，
$$ V(m) \otimes V(n) \cong V(m + n) \oplus V(m + n - 2) \oplus \dots \oplus V(m - n) . $$ {#eq:sltw-clebsch-gordan}
共有$n + 1$个直和项，每个$k = m + n - 2s$（其中$0 \le s \le n$）对应一个$V(k)$。
:::

这就是**克莱布希-戈登公式**。因为$V(m) \otimes V(n) \cong V(n) \otimes V(m)$由$v \otimes w \mapsto w \otimes v$可知，当$m < n$时，最后一个直和项是$V(n - m)$。所以一般情形下是$V(\lvert m - n \rvert)$。

::: proof
由@prop:sltw-complete-reducibility可知，该模是不可约模的直和；这一步在第 2.7 节中证明，不需要本节内容。所以只要找出它的重数就够了。所有重量都形如$m + n - 2s$，其中$0 \le s \le m + n$；这个重量的重数是满足$(i, j)$且$i + j = s$、$0 \le i \le m$和$0 \le j \le n$的数对个数。

设$0 \le 2s \le m + n$。若$s \le n$，则$s \le m$也成立，而$j$可以取$0, \dots, s$中的任意值。这给出$s + 1$个数对。若$n < s$，则$s \le (m + n)/2 \le m$，而$j$可以取$0, \dots, n$中的任意值。这给出$n + 1$个数对。

令$k = m + n - 2s \ge 0$。由@eq:sltw-multiplicity，直和项$V(k)$的个数是$s$的重数减去$s - 1$的重数。当$0 \le s \le n$时它为$(s + 1) - s = 1$，当$s > n$时它为$(n + 1) - (n + 1) = 0$。代入$s = 0, \dots, n$得到$k = m + n, m + n - 2, \dots, m - n$。
:::

@fig:sltw-clebsch-gordan中的钩子通过一幅图再次证明了计数：外钩沿第一行并向下延伸至最后一列。它包含$m + n + 1$个格子，剩下的部分是$V(m - 1) \otimes V(n - 1)$的网格。但钩子不必跨越一个子模。例如，$f(v_0 \otimes w_0) = v_1 \otimes w_0 + v_0 \otimes w_1$并不在第一行和最后一列的张成空间中。@exr:sltw-clebsch-gordan-vectors找到了生成各个直积项的向量。

::: figure fig:sltw-clebsch-gordan {fig=a9-sltw-clebsch-gordan width=0.9}
@fig:sltw-tensor-grid的网格被切成钩状。外层的钩子穿过$5, 3, 1, -1, -3, -5$的$V(5)$的重量，下一个钩子穿过$3, 1, -1, -3$，最后一个钩子穿过$1, -1$。在右边，每个钩子都是一根绳子。
:::

::: example ex:sltw-small-tensors (小张量积)
公式给出$V(1) \otimes V(1) = V(2) \oplus V(0)$，其维度为$4 = 3 + 1$。通过@ex:sltw-primitive-adjoint可知，原始矢量为$x \otimes x$和$x \otimes y - y \otimes x$。项$V(2)$以$x \otimes x$$x \otimes y + y \otimes x$$y \otimes y$为基础，由对称张量构成。项$V(0)$由反对称张量张成。

对于三个因素，我们应用公式两次。由于 $V(2) \otimes V(2) = V(4) \oplus V(2) \oplus V(0)$，
$$ \begin{aligned} V(2) \otimes V(2) \otimes V(1) &= (V(4) \otimes V(1)) \oplus (V(2) \otimes V(1)) \oplus (V(0) \otimes V(1)) \\ &= V(5) \oplus V(3) \oplus V(3) \oplus V(1) \oplus V(1) . \end{aligned} $$
维度是 $3 \cdot 3 \cdot 2 = 18 = 6 + 4 + 4 + 2 + 2$。
:::

## 对称幂

设$V$是$\mathfrak{sl}_2$上的模，且设$k \ge 0$。在@def:wedge-symmetric-power的对称幂$S^kV$上
$$ z(u_1 u_2 \cdots u_k) = \sum_{i=1}^{k} u_1 \cdots (zu_i) \cdots u_k \qquad (z \in \mathfrak{sl}_2,\ u_i \in V) . $$ {#eq:sltw-symmetric-action}
右边关于每个 $u_i$ 是线性的，且在交换 $u_i$ 时不变，因此它定义了一个作用在 $S^kV$ 上的线性算子。在 $z(z'(u_1 \cdots u_k))$ 中，当 $z$ 和 $z'$ 作用于不同因子时，关于 $z$ 和 $z'$ 对称，因此在 $zz' - z'z$ 中抵消；而当两者都作用于 $u_i$ 时，得到 $[z, z']u_i$。因此 $S^kV$ 是一个模。同样地，当使用 $u_1 \wedge \dots \wedge u_k$ 时，若两个因子相等，则得到 $0$，因为 $zu \wedge u + u \wedge zu = 0$，这使得外幂 $\Lambda^kV$ 成为一个模。

::: proposition prop:sltw-symmetric-powers ($V(1)$的对称幂) {lean="none: needs symmetric powers as modules of sl2 and the classification of its modules; Mathlib has neither"}
对每一个$k \ge 0$，$S^kV(1) \cong V(k)$都是$\mathfrak{sl}_2(\mathbb{C})$上的模。
:::

::: proof
$V(1)$ 以 $x, y$ 为基，作用为 @eq:sltw-on-xy。根据 @thm:wedge-symmetric-basis，$S^kV(1)$ 同构于 $x$ 和 $y$ 上次数为 $k$ 的齐次多项式空间，其中乘积 $u_1 \cdots u_k$ 映射为多项式的乘积。在此同构下，@eq:sltw-symmetric-action 是乘积法则。因此，$e$、$h$ 和 $f$ 在 $x$ 和 $y$ 上作为导数作用，其值为 @eq:sltw-on-xy。这些是算子 @eq:sltw-operators，由 @def:sltw-irreducible-module 构成的空间为 $V(k)$。
:::

另一个模块的对称幂不必是不可约的：$S^2V(2) = V(4) \oplus V(0)$，由@exr:sltw-square-of-v2。

::: check chk:sltw-tensor
1. 分解 $V(4) \otimes V(1)$ 并检验其维度。
2. $V(7) \otimes V(3)$有多少个项，其中哪一个是最小的？
3. 哪些$V(k)$出现在$V(1) \otimes V(1) \otimes V(1)$中，出现多少次？
:::
