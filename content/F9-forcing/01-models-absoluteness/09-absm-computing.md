---
title: 计算
---

一个程序能找出16个集合各自知道什么。我们给这些集合编号，在集合中计算公式，并检验每条公理。

## 集合作为数字

阿克曼的F3编码为每个有限递归集合$x$赋予一个自然数$c(x)$（@thm:zfc-ackermann）。集合$x$的编码是$2^{c(y)}$对$y \in x$的和。因此，$y \in x$成立当且仅当$c(x)$的第$c(y)$位是1。前几个编码是
$$ c(0) = 0, \quad c(1) = 2^0 = 1, \quad c(\{1\}) = 2^1 = 2, \quad c(2) = 2^0 + 2^1 = 3 , $$
0 到 15 的编码是 $V_4$的16个元素。因此，$V_4$的编码是 $2^{16} - 1 = 65535$。@fig:absm-codes展示了这些编码上的关系 $\in$。例如，$13 = 8 + 4 + 1$，所以编码为13的集合包含编码为0、2和3的元素。这即是 $\{0, \{1\}, 2\}$。

::: figure fig:absm-codes {fig=f9-absm-codes width=0.95}
$V_4$的16个元素按等级分行排列，依编码表示。若编码为$m$的集合是编码为$n$的集合的元素，则从$m$指向$n$有一条箭头。共有32条箭头，每条都指向更高的一行。指向13的三条箭头为彩色。
:::

一组码$M$是传递的，如果对每一个点$M$，都包含所有有箭头指向它的点。$M$本身是一个数，这个数的各位数字就是$M$的元素。程序遍历所有小于$2^{16}$的数。

```go file=examples/F9/models/models.go region=transitive
var ts []uint64
size := uint64(1) << len(hfset.StageCodes(n)) // V_n has the codes 0, 1, 2, ... as members
for m := uint64(0); m < size; m++ {           // each subset of V_n
    if hfset.IsTransitive(m) {
        ts = append(ts, m)
    }
}
return ts
```

::: example ex:absm-transitive-subsets (统计传递集)
$V_1$、$V_2$、$V_3$和$V_4$的传递子集个数分别为2、3、6和4131（含空集）。对于$V_3 = \{0, 1, \{1\}, 2\}$，我们使用箭头$0 \to 1$、$1 \to \{1\}$、$0 \to 2$和$1 \to 2$。传递子集为
$$ \emptyset, \quad \{0\}, \quad \{0, 1\}, \quad \{0, 1, \{1\}\}, \quad \{0, 1, 2\}, \quad V_3 . $$
它们的编码是0、1、3、7、11和15。在$V_4$的$65536$个子集中，大约每十六个有一个是传递的。
:::

## 公式求值器

::: algorithm alg:absm-evaluate (公式在有限集合中的真值)
一个有限的传递集 $M$，一个公式 $\varphi$，以及一个表 $a$，该表为 $\varphi$ 的每个自由变量提供一个值 $M$。$\varphi$ 中没有变量被绑定两次，也没有变量同时是自由变量和绑定变量。输出：$\varphi^M$ 在 $a$ 处的真值。

1. 如果$\varphi$是$x \in y$或$x = y$：查$a(x)$和$a(y)$，并进行比较。
2. 如果$\varphi$是$\neg \psi$或$\psi \wedge \chi$：计算各部分并合并结果。
3. 如果$\varphi$是$\exists x \in y\ \psi$：令$S = a(y)$。如果$\varphi$是$\exists x\, \psi$：令$S = M$。
4. 对每一个$s \in S$：
   1. 设 $a(x) = s$，并求 $\psi$；
   2. 若结果为真，则停止并给出答案为真。
5. 以答案“假”停止。
:::

其他连接词和$\forall$是缩写。在程序中，`m`是$M$的编码。

```go file=examples/F9/models/models.go region=evaluate
switch g := f.(type) {
case Member:
    *steps++
    return hfset.In(a[g.Left], a[g.Right])
case Equal:
    *steps++
    return a[g.Left] == a[g.Right]
case Not:
    return !Eval(m, g.F, a, steps)
case And:
    return Eval(m, g.F, a, steps) && Eval(m, g.G, a, steps)
case ExistsIn: // the values are the members of a[g.Bound] that are in m
    return search(m, a[g.Bound]&m, g.Var, g.F, a, steps)
case Exists: // the values are all members of m
    return search(m, m, g.Var, g.F, a, steps)
}
```

`ExistsIn`这一行展示了@thm:absm-delta-zero的作用。如果`m`是传递的，那么`a[g.Bound]&m`等于`a[g.Bound]`。因此，在$\Delta_0$公式求值时不会出现模型`m`。

::: example ex:absm-evaluate (这16个集合中，哪些是有序对？)
我们对$V_4$的16个元素逐一计算“$z$是有序对”。编码为2、4、10和12的集合结果为真。它们是
$$ (0, 0) = \{1\}, \quad (1, 1) = \{\{1\}\}, \quad (0, 1) = \{1, 2\}, \quad (1, 0) = \{\{1\}, 2\} . $$
程序进行两次计算，一次在$V_4$中，一次在包含$z$的最小传递集中，两次结果相同。程序使用有界公式
$$ \exists u \in z\ \exists x \in u\ \exists v \in z\ \exists y \in v\ \exists p \in z\ \bigl( p = \{x\} \wedge \exists q \in z\ (q = \{x, y\} \wedge z = \{p, q\}) \bigr) . $$
它一共考察16种情况下的1251个原子公式。如果把前四个量词换成$\exists x\, \exists y$，其中$x$和$y$取遍$V_4$，则考察8850个原子公式。
:::

## 有限集中的公理

程序计算那些本身就是单个语句的公理。分离公理和替换公理有无穷多种情形。对于有限传递集，我们仍能判定它们。

::: proposition prop:absm-finite-models (有限传递集中的公理)
设$M$是一个非空有限的传递集。

1. 对每个$x \in M$，存在不含参数的公式$\delta_x(v)$，使得$\delta_x^M(v)$在$M$中恰好对$v$=$x$成立。
2. 分离在$M$中成立当且仅当$M$中每一个元素的每一个子集都在$M$中。
3. 配对、幂集和无穷在$M$中不成立。替换公理在$M$中仅对$M = \{0\}$成立。
:::

::: proof
*第一部分* 我们用$\in$-递归。设$\delta_x(v)$为公式
$$ \forall u\ \Bigl( u \in v \leftrightarrow \bigvee_{y \in x} \delta_y(u) \Bigr) . $$
析取项是有限的，因为$x$是有限的。在$M$中，这说明$v$的元素正是$x$的元素，所以由外延性得$v = x$。

*第二部分* 一个方向见@prop:absm-axiom-tests。对于另一个方向，设$s \subseteq A \in M$。公式$\bigvee_{y \in s} \delta_y(v)$从$A$中分出$s$。所以由分离公理得$s \in M$。

*第三部分* 设$a \in M$的秩最大。$M$的任何元素都不包含$a$，否则它的秩会更大。这说明配对公理对$a, a$不成立。幂集公理对$a$也不成立，因为这条公理中的集合$p$必须包含$a$本身。$M$中的归纳集会是无限的。若$M \ne \{0\}$，则$M$中秩最小的非零元素只有元素$0$，所以$1 \in M$。替换公理对集合$1 = \{0\}$和公式$\delta_a(y)$的情形，要求有$B \in M$满足$a \in B$，而这不成立。在$M = \{0\}$中没有$x \in A$可供替换，替换公理成立。
:::

表格列出了$V_3$的非空传递子集和$V_4$的其他公理。符号$\bullet$表示真，短横线表示假。

| $M$ | 代码 | 分离 | 并集 | 替换 | 选择 |
|---|---|---|---|---|---|
| $\{0\}$ | 1 | $\bullet$ | $\bullet$ | $\bullet$ | $\bullet$ |
| $\{0, 1\}$ | 3 | $\bullet$ | $\bullet$ | - | $\bullet$ |
| $\{0, 1, \{1\}\}$ | 7 | $\bullet$ | $\bullet$ | - | - |
| $\{0, 1, 2\}$ | 11 | - | $\bullet$ | - | $\bullet$ |
| $V_3$ | 15 | $\bullet$ | $\bullet$ | - | - |
| $V_4$ | 65535 | $\bullet$ | $\bullet$ | - | - |

在$\{0, 1, 2\}$中分离公理不成立，因为缺少$\{1\}$作为$2$的子集。在此处选择公理成立：该$M$中唯一的非空集合是$0$，它具有空的选择函数。在$\{0, 1, \{1\}\}$中选择公理不成立：族$\{1\}$需要选择函数$\{(1, 0)\}$。在$V_4$的4130个非空传递子集中，分离公理在91个中成立，而并集公理在4126个中成立。

没有有限集是配对公理的模型，所以该程序永远找不到力迫法需要的模型。

::: check chk:absm-computing
1. 哪个集合的编码是9？它具有传递性吗？
2. 手工计算“每个非空集合都有一个元素是空集”在$V_3$中的真值。它成立吗？在$\{0, 1\}$中成立吗？
3. 为什么对每个元素多于一个的有限传递集$M$，都有$1 \in M$？
:::
