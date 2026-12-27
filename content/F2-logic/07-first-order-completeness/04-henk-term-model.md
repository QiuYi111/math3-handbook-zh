---
title: 模型这一术语
---

第三步从理论中构建一个结构。结构需要元素，而理论仅提供符号。兰兰的想法是，将闭项本身作为元素。当理论证明两个闭项相等时，它们必须对应同一个元素，因此宇宙是一个闭项的等价类集合。

## 可证闭项的相等性

本节中$T$是语言$\mathcal{L}'$上的一个理论，该语言至少包含一个常量符号，因此存在闭项。设$C$为$\mathcal{L}'$的闭项集合。对于闭项$t$和一个结构$\mathfrak{A}$，其值$t^{\mathfrak{A}}[s]$不依赖于赋值$s$，因为$t$中没有变量，我们将其记为$t^{\mathfrak{A}}$。

::: definition def:henk-closed-term (可证闭项的相等性)
对于闭合项$t$和$u$的$\mathcal{L}'$，设$t \sim_T u$若$T \vdash t = u$。
:::

::: lean def:henk-closed-term
:::

::: proposition prop:henk-congruence (可证相等是一种同余关系。)
1. 关系$\sim_T$是定义在$C$上的等价关系（@def:equivalence-relation）。
2. 设$f$为$n$元函数符号，且$t_i \sim_T u_i$对于$i = 1, \dots, n$。则$f(t_1, \dots, t_n) \sim_T f(u_1, \dots, u_n)$。
3. 设$R$为一个$n$元关系符号，且设$t_i \sim_T u_i$对于$i = 1, \dots, n$。则$T \vdash R(t_1, \dots, t_n)$当且仅当$T \vdash R(u_1, \dots, u_n)$。
:::

::: proof
1. 自反性是规则 ${=}\mathrm{I}$。对称性和传递性属于 @prop:fnd-equality-derived：从由 $T$ 推导出的 $t = u$ 和 $u = v$，我们可以得到由 $T$ 推导出的 $u = t$ 和 $t = v$。
2. 这些是同余关系的@prop:fnd-equality-derived部分，应用于从$T$推出$t_i = u_i$的$n$个推导。对于第3部分，反方向用到了对称性。
:::

::: lean prop:henk-congruence
:::

一个具有第2和第3部分的关系称为“同余”：它保持函数和关系符号。这些部分使得下一个定义独立于我们为类所选择的名称。

::: definition def:henk-term-model (项模型)
**项模型**$T$是结构$\mathfrak{A}_T$，包含以下部分。在$\sim_T$下，写出$t$类的$[t]$。

1. 宇宙是商集 $C / {\sim_T}$（@def:quotient-set）。
2. 对于常量符号 $c$，$c^{\mathfrak{A}_T} = [c]$。
3. 对于一个$n$元函数符号$f$，$f^{\mathfrak{A}_T}([t_1], \dots, [t_n]) = [f(t_1, \dots, t_n)]$。
4. 对于一个$n$元关系符号$R$，$([t_1], \dots, [t_n]) \in R^{\mathfrak{A}_T}$当且仅当$T \vdash R(t_1, \dots, t_n)$。
:::

::: lean def:henk-term-model
:::

::: proposition prop:henk-well-defined (项模型是良定义的)
1. @def:henk-term-model的第3和第4部分不依赖于我们所选择的$t_i$类中的项$[t_i]$。
2. 对每个闭项$t$，都有$t^{\mathfrak{A}_T} = [t]$。
3. 对于闭项$t$和$u$，$\mathfrak{A}_T \models t = u$当且仅当$T \vdash t = u$。对于$n$元关系符号$R$和闭项$t_1, \dots, t_n$，$\mathfrak{A}_T \models R(t_1, \dots, t_n)$当且仅当$T \vdash R(t_1, \dots, t_n)$。
:::

::: proof
1. 对每个$i$，有$[t_i] = [u_i]$，即$t_i \sim_T u_i$。@prop:henk-congruence的第二部分给出$[f(t_1, \dots, t_n)] = [f(u_1, \dots, u_n)]$，第三部分表明第4部分的条件不变。
2. 由$t$进行归纳。对于常量符号，$c^{\mathfrak{A}_T} = [c]$由定义可知。对于$t = f(t_1, \dots, t_n)$，其值为$f^{\mathfrak{A}_T}(t_1^{\mathfrak{A}_T}, \dots, t_n^{\mathfrak{A}_T}) = f^{\mathfrak{A}_T}([t_1], \dots, [t_n]) = [f(t_1, \dots, t_n)]$，由归纳假设及定义的第3部分可得。
3. 由第2部分可知，$\mathfrak{A}_T \models t = u$当且仅当$[t] = [u]$，即$T \vdash t = u$。而$\mathfrak{A}_T \models R(t_1, \dots, t_n)$当且仅当$([t_1], \dots, [t_n]) \in R^{\mathfrak{A}_T}$，由第2部分可知，这就是条件$T \vdash R(t_1, \dots, t_n)$。
:::

::: lean prop:henk-well-defined
:::

因此，项模型使一个原子命题为真，当且仅当$T$推出它。对其他命题，这通常不成立。理论$T = \{P(c) \vee Q(c)\}$既不推出$P(c)$，也不推出$Q(c)$，所以两者在$\mathfrak{A}_T$中都为假，且$\mathfrak{A}_T$不是$T$的模型。下一节的真值引理表明，极大一致的亨金理论的项模型没有这样的毛病。项模型的每个元素都是一个闭项的值。在@exr:henk-numerals中，语言$\{0, S\}$中空理论的项模型是$\mathbb{N}$的复制品。

## 一个例子

::: example ex:henk-term-model (循环的项模型)
设$\mathcal{L}' = \{c, f\}$包含一个常量符号$c$和一个一元函数符号$f$，并记$f^n(c)$为含有$n$个$f$的项。设$T = \{f^4(c) = f(c)\}$。对两边应用$f$共$n$次，由@prop:henk-congruence的第2部分可知，得到$T \vdash f^{n + 4}(c) = f^{n + 1}(c)$对每个$n$成立。由传递性可知，当$m, m' \geq 1$成立且$m - m'$能被$3$整除时，有$f^m(c) \sim_T f^{m'}(c)$。因此，$\mathfrak{A}_T$至多包含四个元素：$[c]$、$[f(c)]$、$[f^2(c)]$和$[f^3(c)]$。

这四个类是不同的。设 $\mathfrak{B}$ 的全集为 $\{0, 1, 2, 3\}$，$c^{\mathfrak{B}} = 0$ 和 $f^{\mathfrak{B}}$ 分别由 $0 \mapsto 1$、$1 \mapsto 2$、$2 \mapsto 3$ 和 $3 \mapsto 1$ 给出。那么 $(f^4(c))^{\mathfrak{B}} = 1 = (f(c))^{\mathfrak{B}}$，因此 $\mathfrak{B}$ 是 $T$ 的一个模型。术语 $c$、$f(c)$、$f^2(c)$ 和 $f^3(c)$ 在 $\mathfrak{B}$ 中具有四个不同的值 $0$、$1$、$2$ 和 $3$。若 $T \vdash f^i(c) = f^j(c)$ 对某个 $i \neq j$ 且满足 $i, j \leq 3$，根据一致性将得出 $\mathfrak{B} \models f^i(c) = f^j(c)$，这为假。因此 $\mathfrak{A}_T$ 有四个元素：$f^{\mathfrak{A}_T}$ 将 $[c]$ 映射到一个长度为 $3$ 的循环中，且它与 $\mathfrak{B}$ 同构。根据 @prop:henk-well-defined 的第3部分，它是 $T$ 的一个模型。@fig:henk-quotient 展示了这些类。
:::

::: figure fig:henk-quotient {fig=f2-henk-quotient width=0.9}
$\{f^4(c) = f(c)\}$的项模型。左图：闭项$c, f(c), f^2(c), \dots$排成一行，相邻两项之间用$f$连接。该等式将$f^4(c)$与$f(c)$连起来，由同余关系，每个$f^{n + 4}(c)$都与$f^{n + 1}(c)$相连。右图：四个等价类，箭头为$f^{\mathfrak{A}_T}$。$[c]$所在的类通向一个长度为$3$的循环。
:::

例子利用一致性来说明两个项不是可证明相等的。对于有限个闭合等式集合，可以通过程序完成这一工作，现在我们给出该程序。

## 同余闭包

设$E$为有限语言中的有限个闭式方程。$E$能推导出哪些闭式方程？固定一个数$d$，令$S$为深度不超过$d$的闭项集合。其中，常量符号的深度为$0$，而$f(t_1, \dots, t_n)$的深度比其所有$t_i$的深度最大值大1。集合$S$是有限的，并且包含其每个项的所有子项。我们取$d$至少为$E$中每个项的深度，以确保这些项属于$S$。该算法在$S$上计算$\sim_E$的等价类：当且仅当$E$推导出这两个项的方程时，$S$中的两个项才归入同一等价类。

::: algorithm alg:henk-congruence-closure (同余闭包)
输入：一个有限的闭式方程集合 $E$ 和一个深度不超过 $d$ 的闭式项集合 $S$，其中 $E$ 中的每一项都属于 $S$。输出：$S$ 的一个划分。

1. 从$S$中的每一项单独列出。
2. 对每一个方程 $t = u$ 的 $E$：合并 $t$ 和 $u$ 的类别
3. 对$S$中的每一对项$f(t_1, \dots, t_n)$和$f(u_1, \dots, u_n)$，若其在同一个类中分别对应$t_i$和$u_i$，则合并这两个类。对每一个$i$重复此过程。当一轮操作中没有发生任何合并时停止。
4. 返回这些类
:::

班级采用并查集结构存储。每个班级是一棵项的树，项按其在$S$中的位置编号，树的根节点表示该班级。`Find`通过追踪父节点到达根节点，并将路径上每个项指向根节点，以便后续调用更高效。`Union`用于合并两棵树：

```go file=examples/F2/termmodel/termmodel.go region=uf
// A UF is a union-find structure on the numbers 0 to n-1. Each class is a tree, parent[i] is the parent of i, and
// the root of the tree is the representative of the class.
type UF struct{ parent []int }

func NewUF(n int) *UF {
    u := &UF{parent: make([]int, n)}
    for i := range u.parent {
        u.parent[i] = i
    }
    return u
}

// Find returns the representative of the class of i, and then points each number on the path from i at it.
func (u *UF) Find(i int) int {
    r := i
    for u.parent[r] != r {
        r = u.parent[r]
    }
    for u.parent[i] != r {
        u.parent[i], i = r, u.parent[i]
    }
    return r
}

// Union merges the classes of i and j, with the smaller representative as the new one, and reports whether the
// classes were different.
func (u *UF) Union(i, j int) bool {
    a, b := u.Find(i), u.Find(j)
    if a == b {
        return false
    }
    u.parent[max(a, b)] = min(a, b)
    return true
}
```

第三步并不比较所有项对。对于每一项$f(t_1, \dots, t_n)$，它形成一个签名：符号$f$以及$t_i$的类的根。具有相同签名的两项必须合并，表格会找出每个签名的第一个项：

```go file=examples/F2/termmodel/termmodel.go region=closure
for _, e := range eqs {
    uf.Union(index[e[0].String()], index[e[1].String()])
}
for changed := true; changed; {
    changed = false
    // sig maps a function symbol with the classes of the arguments to the first term with them
    sig := make(map[string]int)
    for i, t := range terms {
        if len(t.Args) == 0 {
            continue
        }
        key := t.Fun
        for _, a := range t.Args {
            key += " " + strconv.Itoa(uf.Find(index[a.String()]))
        }
        if j, ok := sig[key]; !ok {
            sig[key] = i
        } else if uf.Union(i, j) {
            changed = true
        }
    }
}
```

每次合并使类的数量减少一个，因此合并次数少于$|S|$次，循环最多进行$|S|$轮。在最后一轮中不会发生合并，因此根节点在此轮中不变。于是，任意两个具有相同签名的项属于同一类。

::: proposition prop:henk-closure-correct (同余闭包是正确的)
$S$ 中 $t$ 和 $u$ 的术语，@alg:henk-congruence-closure 将 $t$ 和 $u$ 归为一类当且仅当 $E \vdash t = u$。
:::

::: proof
若输出将$t$和$u$归为一类，则写$t \approx u$。

若$t \approx u$，则$E \vdash t = u$。步骤 2 中的每次合并，连接的是两个论元满足$E \vdash t = u$的项。步骤 3 中的每次合并，连接的是两个论元属于同一类的项。若这些论元可证明相等，则由@prop:henk-congruence的第 2 部分，这两个项也相等。同一类的两个项由一条合并链连接起来，由传递性并根据合并次数作归纳，可得该结论。

如果 $E \vdash t = u$，则 $t \approx u$。我们构建一个模型 $\mathfrak{B}$，该模型以 $E$ 为基础，其中 $t$ 和 $u$ 的值分别为 $[t]$ 和 $[u]$，即 $\approx$ 的类。其论域是 $\approx$ 的类的集合再加上一个额外元素 $\star$。设 $c^{\mathfrak{B}} = [c]$。设 $f^{\mathfrak{B}}(x_1, \dots, x_n) = [f(t_1, \dots, t_n)]$，当且仅当 $S$ 中某个项 $f(t_1, \dots, t_n)$ 对每个 $i$ 满足 $[t_i] = x_i$，否则为 $\star$。这与具体项无关，因为步骤 3 的最后一次遍历将所有此类项归入同一类。令每个关系为空。对 $S$ 中的每个项 $v$，$v^{\mathfrak{B}} = [v]$，通过 $v$ 的归纳法，因为 $v$ 的子项在 $S$ 中。每个 $E$ 中的方程 $t' = u'$ 由步骤 2 得到 $t' \approx u'$，因此 $\mathfrak{B} \models E$。如果 $E \vdash t = u$，则由正确性得 $\mathfrak{B} \models t = u$，因此 $[t] = [u]$。
:::

因此，输出的类就是$\sim_E$在$S$上的限制，它们给出项模型$\mathfrak{A}_E$中由深度不超过$d$的项所命名的部分。结构$\mathfrak{B}$是$E$的模型，并且它使每一个$E$无法推导的等式都不成立。函数`Structure`用于构造这个结构，测试会检验它是$E$的模型。对于$E = \{f^n(c) = c\}$和$d = 3n$，测试确认了$f^i(c)$的$n$个类在模$n$意义下与$i$的关系。对于$E = \{f^2(c) = c, f^3(c) = c\}$，测试找到一个类，因为$f(c) = f^3(c) = f(f^2(c))$和$f^2(c) = c$推出$f(c) = c$。

::: check chk:henk-term-model
1. 在@ex:henk-term-model中，$f^{10}(c)$属于哪一类？
2. 设$T = \{c = d\}$为语言$\{c, d, f\}$中的一个理论，其中$f$是一元运算。$\mathfrak{A}_T$有多少个元素？请给出它的各个类。
3. 在证明@prop:henk-closure-correct时，为什么需要元素$\star$？找出一个项$f(v)$，使得$v \in S$成立而$f(v) \notin S$不成立。
:::
