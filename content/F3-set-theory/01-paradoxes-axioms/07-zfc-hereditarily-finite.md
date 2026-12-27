---
title: 遗传有限集
---

只用配对、并集和幂集，从$\emptyset$出发经过有限步，能构造出哪些集合？本节描述所有这样的集合，为每个集合用自然数编码，并证明它们共同满足 ZFC 中除无穷公理以外的所有公理。因此，无穷公理不能由其他公理推出，而且计算机可以把每个这样的集合存成一个整数。

## 各个阶段

按$n$递归定义集合$H_n$：
$$ H_0 = \emptyset, \qquad H_{n+1} = \mathcal{P}(H_n) . $$
所以$H_1 = \{\emptyset\}$、$H_2 = \{\emptyset, \{\emptyset\}\}$和$H_3 = \{\emptyset, \{\emptyset\}, \{\{\emptyset\}\}, \{\emptyset, \{\emptyset\}\}\}$，如@ex:zfc-power-small所示。集合$H_n$有$t(n)$个元素，其中$t(0) = 0$且$t(n + 1) = 2^{t(n)}$。数字$t(n)$依次是$0, 1, 2, 4, 16, 65536$，而$t(6) = 2^{65536}$有 19729 个十进制数字。

::: definition def:zfc-hereditarily-finite (遗传有限集)
如果对某个自然数$n$有$x \in H_n$，就称集合$x$是**遗传有限集**。我们用$\mathrm{HF}$表示遗传有限集的类。
:::

::: lean def:zfc-hereditarily-finite
:::

这个名称的由来如下。每个$H_n$都是有限集，所以每个遗传有限集的元素都有限；它的元素在$H_{n-1}$中，所以这些元素也有限；如此往下类推。反过来，在基础公理下，一个集合是遗传有限的，当且仅当它本身有限，它的元素有限，它们元素的元素也有限，如此类推（@exr:zfc-hf-finite）。有了无穷公理，由替换公理和并集公理可知，$\mathrm{HF} = \bigcup \{H_n : n \in \omega\}$是一个集合。第十章称它为$V_\omega$。

::: lemma lem:zfc-stages (各个阶段逐步增大)
对每一个$n$：

1. $H_n \subseteq H_{n+1}$;
2. 如果$x \in H_n$和$y \in x$，那么$y \in H_n$；
3. 如果 $x \subseteq H_n$，那么 $x \in H_{n+1}$。
:::

::: proof
第三部分是$H_{n+1}$的定义。我们通过关于$n$的归纳法同时证明前两部分。对于$n = 0$，无需证明，因为$H_0$为空。假设$n$的两部分成立。令$x \in H_{n+1}$，所以$x \subseteq H_n$。由$n$的第1部分，得$x \subseteq H_{n+1}$，因此$x \in H_{n+2}$。这是$n + 1$的第1部分。若$y \in x$，则$y \in H_n \subseteq H_{n+1}$。这是$n + 1$的第2部分。
:::

::: lean lem:zfc-stages
:::

由第 2 部分可知，遗传有限集的元素也是遗传有限的。具有这种性质的类称为*传递*的。第二章把传递集作为主要工具。

## 阿克曼编码

每个自然数$n$都有唯一的二进制展开式$n = \sum_{i \in B(n)} 2^i$，其中$B(n)$是$n$的二进制表示中所有 1 所在的位置组成的有限集。例如$B(11) = \{0, 1, 3\}$，因为$11 = 2^0 + 2^1 + 2^3$。由于对每个$i \in B(n)$都有$i < 2^i \le n$，所以$B(n)$中的每个元素都小于$n$。因此，我们可以用强递归定义集合$d(n)$：
$$ d(n) = \{d(i) : i \in B(n)\} . $$
于是$d(0) = \emptyset$，因为$B(0)$是空集；并且$d(1) = \{d(0)\} = \{\emptyset\}$。接着$d(2) = \{d(1)\} = \{\{\emptyset\}\}$、$d(3) = \{d(0), d(1)\} = \{\emptyset, \{\emptyset\}\}$和$d(11) = \{d(0), d(1), d(3)\} = \{\emptyset, \{\emptyset\}, \{\emptyset, \{\emptyset\}\}\}$。@fig:zfc-hf-trees把集合$d(0)$到$d(15)$画成树。

::: figure fig:zfc-hf-trees {fig=f3-zfc-hf-trees width=0.95}
集合$d(0)$到$d(15)$的树状图。一个节点的子节点就是它的元素，没有子节点的节点是$\emptyset$。每棵树下方标出它的代码$n$，分别用十进制和二进制表示。$n$中为 1 的二进制位指明子节点：树$n$以树$i$为子节点，当且仅当$n$的第$i$位是 1。
:::

::: theorem thm:zfc-ackermann (阿克曼编码)
映射 $d$是从 $\mathbb{N}$ 到 $\mathrm{HF}$ 的双射。其反函数 $c$ 满足
$$ c(x) = \sum_{y \in x} 2^{c(y)} $$
对每个$x \in \mathrm{HF}$成立。对于遗传有限集$x$和$y$，$y \in x$当且仅当$c(x)$的第$c(y)$位是 1，此时$c(y) < c(x)$。集合$H_n$是$\{d(i) : i < t(n)\}$。
:::

::: proof
$d$是单射的。我们通过关于$k$的强归纳法证明：若$\max(m, n) = k$且$d(m) = d(n)$，则$m = n$。设$i \in B(m)$。则$d(i) \in d(m) = d(n)$，所以$d(i) = d(j)$对某个$j \in B(n)$成立。$i$和$j$均小于$k$，因此由归纳假设得$i = j$。所以$B(m) \subseteq B(n)$。同样地，$B(n) \subseteq B(m)$成立。所以$m$和$n$具有相同的二进制展开，且$m = n$。

*$d$的像。* 我们对$k$归纳证明$H_k = \{d(i) : i < t(k)\}$。当$k = 0$时，两边都是空集。假设结论对$k$成立。设$n < t(k + 1) = 2^{t(k)}$。则$B(n) \subseteq \{0, \dots, t(k) - 1\}$，由归纳假设得$d(n) \subseteq H_k$，从而$d(n) \in H_{k+1}$。反过来，设$x \in H_{k+1}$，则$x \subseteq H_k$。每个$y \in x$都对某个$i_y < t(k)$等于$d(i_y)$；由于$d$是函数，不同的$y$对应的数$i_y$也不同。令$n = \sum_{y \in x} 2^{i_y}$。则$n < 2^{t(k)}$，$B(n) = \{i_y : y \in x\}$，并且$d(n) = x$。

所以$d$把$\mathbb{N}$映射到$\mathrm{HF}$上，因为$t(k) \to \infty$，并且$d$是双射。设$c$是它的逆映射。若$x = d(n)$，则集合$B(n)$是$\{c(y) : y \in x\}$，这就给出了$c(x)$的公式和成员关系的规则。如果$y \in x$，那么$c(y) < 2^{c(y)} \le c(x)$。
:::

隶属规则使$\mathrm{HF}$变为算术。关系$y \in x$变成“$c(x)$的第$c(y)$位是1”，计算机可通过一次移位操作进行检测。阿克曼于1937年在其一篇关于集合论一致性的论文中引入了这种编码[@ackermann1937]。

::: example ex:zfc-codes (小集合的码)
$\{\emptyset, \{\{\emptyset\}\}\}$的编码是$2^{c(\emptyset)} + 2^{c(\{\{\emptyset\}\})} = 2^0 + 2^2 = 5$，因为$c(\{\{\emptyset\}\}) = 2^{c(\{\emptyset\})} = 2^1$。反过来，$13 = 2^0 + 2^2 + 2^3$，所以$d(13) = \{d(0), d(2), d(3)\} = \{\emptyset, \{\{\emptyset\}\}, \{\emptyset, \{\emptyset\}\}\}$。$H_n$的编码是$\sum_{i < t(n)} 2^i = 2^{t(n)} - 1 = t(n+1) - 1$，因此$H_0, \dots, H_4$的编码是$0, 1, 3, 15, 65535$。
:::

## 把编码写成程序

两个映射$c$和$d$分别是树上的递归和二进制位上的递归。

::: algorithm alg:zfc-ackermann (阿克曼编码)
1. encode($x$): 令$n = 0$；对于$x$的每个元素$y$：把$n$的第 encode($y$) 位设为 1；返回$n$
2. decode($n$): 令$x = \emptyset$；对于每个$i$，如果$n$的第$i$位等于 1：把 decode($i$) 加入$x$；返回$x$
:::

包 examples/F3/hfset 把集合存为`Tree`，即其元素组成的切片；把编码存为`*big.Int`，因为编码增长很快。重复设置已经为 1 的位不会改变任何东西，所以重复列出的元素只算一次，这符合外延公理的要求。

```go file=examples/F3/hfset/hfset.go region=encode
n := new(big.Int)
for _, y := range t {
    c := Encode(y)
    if !c.IsInt64() || c.Int64() > 1<<30 {
        panic("hfset: a member has a code too large for a bit position")
    }
    n.SetBit(n, int(c.Int64()), 1) // add 2^code(y), once for each member
}
return n
```

```go file=examples/F3/hfset/hfset.go region=decode
t := Tree{}
for i := 0; i < n.BitLen(); i++ {
    if n.Bit(i) == 1 {
        t = append(t, Decode(big.NewInt(int64(i)))) // bit i is set: the set with code i is a member
    }
}
return t
```

第 1.3 节和第 1.4 节中的运算变成编码上的位运算。小于$2^{64}$的编码可以存入`uint64`，其元素的编码都小于 64。

::: algorithm alg:zfc-hf-ops (码的运算)
1. 成员关系：当$x$的第$y$位为 1 时，$y \in x$成立
2. 配对：$\{a, b\}$的编码为$2^a \mathbin{|} 2^b$，其中$|$表示按位或
3. 并集：$\bigcup x$的编码是$y_1 \mathbin{|} \dots \mathbin{|} y_k$，其中$y_1, \dots, y_k$是$x$的元素。
4. 分离：$\{y \in x : p(y)\}$的编码与$x$的编码相同，只是把不满足$p$的$y$所在的位设为 0
5. 幂集：$\mathcal{P}(x)$在所有$s$上的编码是$\sum 2^s$，其中$s \mathbin{\&} x = s$，$\&$是按位与
:::

第3步成立，因为$y_i$的各位是$y_i$的元素，所以结果的某一位被置位，当且仅当它属于$x$中的某个元素。第5步成立，因为$x$的子集是那些其各位是$x$中某些位的编码。程序按照规则$s \mapsto (s - 1) \mathbin{\&} x$遍历这些子掩码，从$x$到0，每个子掩码恰好出现一次。

```go file=examples/F3/hfset/hfset.go region=union
var u uint64
for _, y := range Members(x) {
    u |= y // the bits of y are the members of y
}
return u
```

```go file=examples/F3/hfset/hfset.go region=power
p := new(big.Int)
for s := x; ; s = (s - 1) & x { // the subsets s of x, from x down to 0
    p.SetBit(p, int(s), 1)
    if s == 0 {
        break
    }
}
return p
```

测试验证对所有码 $x < 2^{12}$ 都满足 $\lvert \mathcal{P}(x) \rvert = 2^{\lvert x \rvert}$，以及一个元素列表及其带重复的排列生成相同的码。它们还验证每个非空码都有一个 $\in$-极小元素，即其最低位。最后，它们计算 $H_0, \dots, H_4$ 的码：$H_4$ 的码是 $65535$，$H_5$ 的码有 $65536$ 位。

## 除无穷公理外，所有公理的模型

我们说一个公式在$\mathrm{HF}$中成立，是指当每个量词$\forall x$和$\exists x$只在良基有限集上取值时，该公式为真。这等价于在 F2 意义下，该公式在结构$(\mathrm{HF}, \in)$中为真。

::: theorem thm:zfc-hf-model (有限递归集作为模型)
ZFC公理体系中除无穷公理外的每一公理都成立于$\mathrm{HF}$。无穷公理的否定成立于$\mathrm{HF}$。
:::

::: proof
我们使用@lem:zfc-stages和@thm:zfc-ackermann。有限递归集的元素也是有限递归集，并且有限集$x \subseteq \mathrm{HF}$属于$\mathrm{HF}$：每个元素都属于某个$H_{n}$，取$n$大于所有这些，于是$x \subseteq H_n$，因此$x \in H_{n+1}$。

*扩张性。* 如果$x, y \in \mathrm{HF}$具有相同的有限递归元素，则它们具有相同的元素，因为它们的所有元素都是有限递归的。所以$x = y$。

*分离*。对于$x \in \mathrm{HF}$和一个公式$\varphi$，集合$\{y \in x : \varphi(y) \text{ holds in } \mathrm{HF}\}$是$\mathrm{HF}$的一个有限子集，因此属于$\mathrm{HF}$。

*配对、并集和幂集。* 对于$a, b \in \mathrm{HF}$，集合$\{a, b\}$是$\mathrm{HF}$的有限子集。对于$x \in \mathrm{HF}$，集合$\bigcup x$是有限个有限递归集之集的有限并集，因此属于$\mathrm{HF}$。若$x \subseteq H_n$，则$x$的每个子集都属于$H_{n+1}$，因此$\mathcal{P}(x) \subseteq H_{n+1}$和$\mathcal{P}(x) \in H_{n+2}$。在每种情况下，公理所要求的集合就是实际的集合，且它属于$\mathrm{HF}$。

*替换。* 设$\psi$在量词只取$\mathrm{HF}$中的值时定义一个在$x \in \mathrm{HF}$上的类函数$F$。对$y \in x$的取值$F(y)$是有限递归集，且这样的值只有有限个。因此$F[x]$是$\mathrm{HF}$的有限子集，并且它属于$\mathrm{HF}$。

*基础。* 设$x \in \mathrm{HF}$非空，设$y$为其编码最小的元素。若$z \in y \cap x$，则由@thm:zfc-ackermann有$c(z) < c(y)$，这与$y$的选择矛盾。所以$y \cap x = \emptyset$。

*选择。* 设$\mathcal{F} \in \mathrm{HF}$为一组非空集合。设$f(X)$是$X$中编码最小的元素。函数$f$是由有限递归集组成的有序对构成的有限集。用第2章的编码，每个这样的有序对都属于$\mathrm{HF}$，因此$f \in \mathrm{HF}$。

*无穷公理不成立。* 归纳集包含不同的集合$\emptyset, S(\emptyset), S(S(\emptyset)), \dots$（@exr:zfc-successors-differ），所以它是无限的。每个有限递归集都是有限的，所以没有一个是归纳集。
:::

::: lean thm:zfc-hf-model
:::

所以，若 ZFC 一致，则不含无穷公理的 ZFC 公理不能证明无穷公理。若能，证明也可在$\mathrm{HF}$内部进行，而在那里无穷公理为假，于是 ZFC 会证明一个矛盾。在这个意义上，无穷公理是唯一使集合论超出有限的那条公理。其他公理只是由有限集构造有限集。

::: check chk:zfc-hereditarily-finite
1. 计算 $d(6)$ 和 $d(9)$，并找出 $\{\{\emptyset\}, \{\emptyset, \{\emptyset\}\}\}$ 的代码。
2. 编码为11的集合包含哪些元素（以编码表示）？其并集的编码是什么？
3. 为什么$\omega$不在$\mathrm{HF}$中？
:::
