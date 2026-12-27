---
title: 陪集枚举
---

$\langle a, b \mid a^2, b^3, (ab)^3 \rangle$有多少个元素？冯·迪克定理给出了一个下界：$A_4$中的$(1\ 2)(3\ 4)$和$(1\ 2\ 3)$满足这些关系，并生成$A_4$，因此该群至少有12个元素。为了得到上界，我们需要只利用关系列出所有元素，或列出子群的陪集。托德与科克瑟于1936年[@toddcoxeter1936]提出了一种方法。@fig:pres-coset-table展示了该群的结果。

## 陪集表

设$G = \langle S \mid R \rangle$，其中$S$与$R$都是有限集，并设$H$是由一些词$w_1, \dots, w_m$生成的子群。我们考虑右陪集$Hg$。该群从右边作用在这些陪集上：右陪集$Hg$乘以$x$得到$Hgx$。映射$Hg \mapsto g^{-1} H$是从右陪集到左陪集的双射，因此共有$[G : H]$个右陪集。

对于表格的一行$i$和一个词$w = x_1 \cdots x_n$，从$i$开始读$w$，意味着依次遵循条目$i \cdot x_1$，然后$(i \cdot x_1) \cdot x_2$，依此类推。我们把读完后所在的行记作$i \cdot w$。

::: definition def:pres-coset-table (陪集表)
一个$H$在$G = \langle S \mid R \rangle$中的陪集表是一个具有$1, \dots, N$行及每种字母$x \in S \cup S^{-1}$一列的表格。其条目$i \cdot x$是行，且
1. $i \cdot x = j$当且仅当$j \cdot x^{-1} = i$；
2. 从每一行$i$读取每个关系词$r \in R$，都会回到$i$；
3. 从第1行读取每个$w_k$会回到第1行；
4. 每一行都是某个词$u$对应的$1 \cdot u$。
:::

找出陪集表的过程称为**陪集枚举**。一个表是$H$的施雷尔图以列表形式表示：为每一行画一个顶点，并从$i$指向$i \cdot x$画一条标记为$x$的箭头。对于$H = \{e\}$，这即是$G$的卡耶图。

::: proposition prop:pres-todd-coxeter (表格统计了陪集)
设$H$在$G$中的陪集表有行$1, \dots, N$。假设每行$i$对应一个词$u_i$，满足$u_1 = 1$，使得当$i \cdot x = j$成立时，$H u_i x = H u_j$在$G$中。则$N = [G : H]$，且$i \mapsto H u_i$是从行到$H$的右陪集的双射。
:::

::: proof
首先，从某一行读取一个词$w$的结果，只取决于$w$所表示的$G$中的元素。由条件1，从任意一行读取$x x^{-1}$都会回到该行，所以读取结果只取决于$w$的既约形式。从行$i$读取$g r g^{-1}$（其中$r \in R$）会到达$j = i \cdot g$，由条件2回到$j$，再回到$i$。因此$\langle\langle R \rangle\rangle$中的元素固定每一行，表示$G$中同一元素的两个词会到达同一行。于是$G$从右边作用在各行上，并且由条件3，$H$中的每个元素都固定第1行。

映射$\beta : Hg \mapsto 1 \cdot g$是良定义的：对于$h \in H$，$1 \cdot (hg) = (1 \cdot h) \cdot g = 1 \cdot g$。它由条件4可知是满射。所以$N \leq [G : H]$。

映射 $\alpha : i \mapsto H u_i$是满射。令 $g = x_1 \cdots x_n$，并设 $i_0 = 1$和 $i_k = i_{k-1} \cdot x_k$。由假设 $H u_{i_k} = H u_{i_{k-1}} x_k$，可知 $H u_{i_n} = H u_1 x_1 \cdots x_n = Hg$。因此 $[G : H] \leq N$。两个集合都有 $N$个元素，且满射映射 $\alpha$是双射。
:::

词$u_i$记录了每一行为什么代表一个陪集。下面的方法在运行过程中生成这些词，并且只有当等式$H u_i x = H u_j$在$G$中已知成立时，才填入相应的表项。

## 手工初步枚举

设$G = \langle a, b \mid a^2, b^2, (ab)^3 \rangle$和$H = \langle a \rangle$。由于$a^2 = b^2 = e$，在$G$中有$a^{-1} = a$和$b^{-1} = b$，所以我们为$a$保留一列，为$b$保留一列，并且$i \cdot a = j$也意味着$j \cdot a = i$。

1. 第1行代表$H$，其中$u_1 = 1$。由于$a \in H$，有$Ha = H$，所以$1 \cdot a = 1$。
2. $1 \cdot b$这一格为空。我们定义新的行$2 = 1 \cdot b$，其中$u_2 = b$。于是$2 \cdot b = 1$。
3. 从第1行读取$(ab)^3 = ababab$：$1 \xrightarrow{a} 1 \xrightarrow{b} 2$，而$2 \cdot a$为空。我们定义$3 = 2 \cdot a$，其中$u_3 = ba$，于是$3 \cdot a = 2$。
4. 从第1行反向读取同一个关系式。最后一个字母是$b$，且$2 \cdot b = 1$，所以读完最后一个字母之前你在第2行。读完字母$a$之前你在第$2 \cdot a = 3$行。正向看，读完$a b a$之后你在第3行。第四个字母$b$必须从第3行指向第3行：我们推出$3 \cdot b = 3$。

现在每个格子都已填满：

| 行 | $a$ | $b$ |
|---|---|---|
| 1 | 1 | 2 |
| 2 | 3 | 1 |
| 3 | 2 | 3 |

可以验证，每个关系式从每一行读起都会回到该行。例如，从第2行读$ababab$，依次经过$3, 3, 2, 1, 1, 2$。所以由@prop:pres-todd-coxeter得$[G : H] = 3$。由于$a^2 = e$，子群$H$至多有2个元素，且$|G| \leq 6$。对换$(1\ 2)$和$(2\ 3)$满足这些关系，并生成$S_3$，所以由冯·迪克定理得$|G| \geq 6$。因此$G \cong S_3$。在各行上，$a$的作用是$(2\ 3)$，$b$的作用是$(1\ 2)$：陪集上的作用就是$S_3$本身。

## 方法

托德和科克瑟的方法重复三种步骤。定义：把空表项$i \cdot x$填为新行$j$，并记下词$u_j = u_i x$。推导：即上面的第4步，从某一行正向和反向读一个关系式，留下一处空缺，再由该关系式填上。重合：正向和反向读取在不同的行$p \neq q$相遇。于是$H u_p = H u_q$，我们合并这两行。合并会迫使更多的合并，因为$p \cdot x$和$q \cdot x$也必须一致。

::: algorithm alg:pres-todd-coxeter (陪集枚举)
输入：有限展示$\langle S \mid R \rangle$，以及生成$H$的词$w_1, \dots, w_m$。输出：$H$的陪集表。

1. 从第1行和一个空表开始。从第1行读取每个$w_k$，通过定义、推导和重合填补空缺。
2. 按顺序取行$c = 1, 2, \dots$。如果行$c$已经并入更早的行，就跳过它。否则从行$c$读取每个关系式，用同样的方法填补空缺。然后通过定义填上行$c$的其余空表项。
3. 没有行剩下时停止。未合并的行按顺序编号，就构成这张表。
:::

这种工作顺序是哈塞尔格罗夫、利奇和特罗特的策略。每一步都保持@prop:pres-todd-coxeter的性质：只有当$H u_i x = H u_j$在$G$中成立时，才填入表项$i \cdot x = j$。方法停止时，表格满足条件1至4，行数为$[G : H]$。当$[G : H]$有限时，方法在有限步后停止。我们不证明这一点，而且步数可能比指数大得多。程序包`toddcoxeter`按下述方式从某一行的两个方向读取一个词。

```go file=examples/A3/toddcoxeter/toddcoxeter.go region=scan
f, i := c, 0        // the forward trace has reached f after i letters
b, j := c, len(w)-1 // the backward trace has reached b before letter j
for {
    for i <= j && e.table[f][col(w[i])] >= 0 {
        f = e.table[f][col(w[i])]
        i++
    }
    if i > j { // the trace closes: f and b are the same coset
        if f != b {
            e.coincidence(f, b)
        }
        return nil
    }
    for j >= i && e.table[b][col(-w[j])] >= 0 {
        b = e.table[b][col(-w[j])]
        j--
    }
    if j < i {
        e.coincidence(f, b)
        return nil
    }
    if i == j { // one gap: a deduction
        e.table[f][col(w[i])] = b
        e.table[b][col(-w[i])] = f
        return nil
    }
    if err := e.define(f, col(w[i])); err != nil {
        return err
    }
}
```

函数`coincidence`合并两行以及由合并引发的所有行，保留较小的数值。主循环是第2步。

```go file=examples/A3/toddcoxeter/toddcoxeter.go region=hlt
for c := 0; c < len(e.table); c++ {
    for _, r := range relators {
        if e.p[c] != c {
            break // row c was identified with an earlier row
        }
        if err := e.scan(c, r); err != nil {
            return nil, err
        }
    }
    if e.p[c] != c {
        continue
    }
    for x := 0; x < 2*k; x++ {
        if e.table[c][x] < 0 {
            if err := e.define(c, x); err != nil {
                return nil, err
            }
        }
    }
}
```

## 这个群 $A_4$

对于$G = \langle a, b \mid a^2, b^3, (ab)^3 \rangle$和$H = \langle a \rangle$，程序定义了七行。其中一行与前面某一行代表同一个陪集，最后剩下六行。@fig:pres-coset-table展示了这张表及其施雷尔图。

::: figure fig:pres-coset-table {fig=a3-pres-coset-table width=0.95}
(a) $\langle a \rangle$在$\langle a, b \mid a^2, b^3, (ab)^3 \rangle$中的陪集表。(b) 同一张表用图表示。箭头是$b$对应的表项，它们构成两个三角形$1 \to 2 \to 3$和$4 \to 5 \to 6$。线段是$a$对应的表项，因为$a^2 = e$，它们成对出现，并在第1行和第6行有自环。
:::

在表中从第1行读$(ab)^3$：$1 \xrightarrow{a} 1 \xrightarrow{b} 2 \xrightarrow{a} 4 \xrightarrow{b} 5 \xrightarrow{a} 3 \xrightarrow{b} 1$。所以$[G : \langle a \rangle] = 6$，且$|G| \leq 6 \cdot 2 = 12$。结合$A_4$给出的下界，得$|G| = 12$和$G \cong A_4$。在各行上，$a$的作用是$(2\ 4)(3\ 5)$，$b$的作用是$(1\ 2\ 3)(4\ 5\ 6)$。这两个置换生成一个阶为12的群，即$A_4$作用在二阶子群的六个陪集上。

## 一个给定群的阶

取$H = \{e\}$，即没有任何生成词的情况，各行就是$G$的元素，行数就是$|G|$。该程序包的测试给出以下阶数。

| 展示 | 阶 | 群 |
|---|---|---|
| $\langle a, b \mid a^3, b^2, abab \rangle$ | 6 | $S_3$ |
| $\langle a, b \mid a^n, b^2, abab \rangle$, $n = 4, 5, 7$ | $2n$ | $D_n$ |
| $\langle a, b \mid a^2, b^3, (ab)^3 \rangle$ | 12 | $A_4$ |
| $\langle a, b \mid a^2, b^3, (ab)^4 \rangle$ | 24 | $S_4$ |
| $\langle a, b \mid a^2, b^3, (ab)^5 \rangle$ | 60 | $A_5$ |
| $\langle a, b \mid a^4, a^2 b^{-2}, b a b^{-1} a \rangle$ | 8 | $Q_8$ |
| $\langle a, b \mid a^3, b^3, a b a^{-1} b^{-1} \rangle$ | 9 | $\mathbb{Z}/3 \times \mathbb{Z}/3$ |
| $\langle a, b \mid a b a^{-1} b^{-2}, b a b^{-1} a^{-2} \rangle$ | 1 | 平凡的 |

程序求出这些阶，最后一列中的群来自冯·迪克定理，如$A_4$所示。很多工作都是由重合完成的。对于阶为60的群，程序定义了82行，其中22行并入了其他行。对于@sec:pres-presentations给出的平凡群，程序定义了12行，它们全都并入了第1行。对于$\langle a, b \mid a b a^{-1} b^{-1} \rangle \cong \mathbb{Z}^2$，枚举永远不会停止，程序在达到固定的行数后放弃。

::: check chk:pres-todd-coxeter
1. 在上面的表$S_3$中，从第1行读出$b a b a$。$H b a$是哪个陪集？
2. 在@fig:pres-coset-table中，找出第$1 \cdot b a b^{-1}$行，并验证$b^{-1}$在每一行中都能抵消$b$。
3. 为什么对无限群的展示在$H = \{e\}$上做陪集枚举永远不会停止？
:::
