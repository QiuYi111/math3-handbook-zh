---
title: 有序对作为集合
---

在F1中，有序对$(a, b)$是一种新对象，由一个规则（@def:sets-ordered-pair）定义：两个有序对相等当且仅当它们的第一个元素相等，且第二个元素也相等。ZFC中只有集合这一类对象，因此有序对也必须是集合。我们需要一个集合，它由$a$和$b$通过公理构造而成，从中可以按正确顺序读出$a$和$b$。集合$\{a, b\}$不起作用，因为$\{a, b\} = \{b, a\}$。它丢失了顺序。

## Kuratowski 对

想法是将第一个元素单独放入一个集合中。

::: definition def:zrel-kuratowski-pair (库拉托夫斯基对)
对于集合$a$和$b$，$a$与$b$的**库拉托夫斯基对**是集合
$$ (a, b) = \{\{a\}, \{a, b\}\} . $$
我们称$a$为它的*第一个坐标*，称$b$为它的*第二个坐标*。
:::

::: lean def:zrel-kuratowski-pair
:::

由配对公理保证这个有序对存在，共用了三次：一次得到$\{a\} = \{a, a\}$，一次得到$\{a, b\}$，一次得到由这两个集合组成的集合。@fig:zrel-kuratowski把它画成一棵树。第一个坐标$a$同时出现在有序对的两个元素中，而第二个坐标$b$只出现在其中一个元素中，除非$b = a$。

::: figure fig:zrel-kuratowski {fig=f3-zrel-kuratowski width=0.85}
有序对$(a, b)$作为隶属树：一个节点的子节点就是它的元素。左图：当$a \ne b$时，这个有序对有两个元素$\{a\}$和$\{a, b\}$，且$a$同时在这两个元素之下。右图：当$a = b$时，两个元素是同一个集合$\{a\}$，所以$(a, a) = \{\{a\}\}$只有一个元素。
:::

::: example ex:zrel-small-pairs (小集合的配对)
设$0 = \emptyset$和$1 = \{\emptyset\}$，如第2.4节所定义。那么
$$ (0, 0) = \{\{0\}\} = \{1\}, \qquad (0, 1) = \{\{0\}, \{0, 1\}\}, \qquad (1, 0) = \{\{1\}, \{0, 1\}\} . $$
集合$(0, 1)$和$(1, 0)$不同：第一个集合含有元素$\{0\}$，第二个不含，因为$\{1\} \ne \{0\}$。在第1.7节的编码中，$\{0\}$的编码是$2^0 = 1$，$\{0, 1\}$的编码是$2^0 + 2^1 = 3$，所以$(0, 1)$的编码是$2^1 + 2^3 = 10$。
:::

## 主要性质

如果这个定义满足F1对有序对提出的性质，它就是正确的。

::: theorem thm:zrel-pair (这一对的性质)
对于所有集合 $a, b, c, d$：
$$ (a, b) = (c, d) \quad \text{if and only if} \quad a = c \text{ and } b = d . $$
:::

::: proof
若$a = c$且$b = d$，则两个有序对由相同集合构成，因此相等。反过来，设$(a, b) = (c, d)$。我们分两种情况。

情形$a = b$。此时$(a, b) = \{\{a\}\}$只有一个元素。所以$(c, d)$也只有一个元素，且$\{c\} = \{c, d\}$，由此得$c = d$。然后$\{\{a\}\} = \{\{c\}\}$，所以$\{a\} = \{c\}$$a = c$。因此$a = b = c = d$。

情形$a \ne b$。此时$(a, b)$有两个元素，所以$(c, d)$有两个元素，且$c \ne d$。$(a, b)$的元素$\{a\}$只有一个元素，所以在$(c, d)$中，它必定是那个只含一个元素的元素，即$\{c\}$。因此$\{a\} = \{c\}$和$a = c$。另一个元素也必须相等：$\{a, b\} = \{c, d\} = \{a, d\}$。由$b \ne a$和$b \in \{a, d\}$，得$b = d$。
:::

::: lean thm:zrel-pair
:::

所以库拉托夫斯基对满足@def:sets-ordered-pair，从现在起“有序对”就指这个集合。在F1中只用到有序对规则的证明仍然有效。这个集合还有其他规则没有给出的性质，例如$\{a\} \in (a, b)$。数学中没有任何内容依赖于这些性质，换一种有序对的定义也同样可行。@exr:zrel-other-pair给出了一个例子。

## 读出坐标

如何从集合$p = (a, b)$中找出$a$和$b$？第一个坐标是$p$的每个元素都含有的那个元素：
$$ \bigcap p = \{a\} \cap \{a, b\} = \{a\}, \qquad \bigcup p = \{a\} \cup \{a, b\} = \{a, b\} . $$
所以$a$是$\bigcap p$中唯一的元素。第二个坐标是$\bigcup p$中不属于$a$的元素；如果$\bigcup p$只有一个元素，就是$a$本身。这两种描述只用到$\in$和$=$，所以“$x$是$p$的第一个坐标”可以写成第1.2节中的公式。这正是下一节用分离公理从更大集合中切出有序对集合时所需要的。

同样的想法可以给出有序三元组和数列。我们令$(a, b, c) = ((a, b), c)$，一般地令$(a_1, \dots, a_{n+1}) = ((a_1, \dots, a_n), a_{n+1})$。使用两次@thm:zrel-pair可知，$(a, b, c) = (a', b', c')$当且仅当$a = a'$、$b = b'$ 和$c = c'$。第2.3节给出了构造数列的另一种方法：长度为$n$的数列是定义在$\{0, 1, \dots, n - 1\}$上的函数。

## 有序对作为编码

对于有限传承集合，配对是编码上的一个计算。如果$a$和$b$的编码分别是$a$和$b$，那么$\{a\}$的编码是$2^a$，且当$a \ne b$时，$\{a, b\}$的编码是$2^a + 2^b$。

::: algorithm alg:zrel-pair (有序对及其坐标)
1. 配对($a$, $b$)：令 $s = 2^a$ 和 $p = s \mathbin{|} 2^b$；若 $p = s$，返回成员列表 $[s]$；否则返回 $[s, p]$
2. 坐标（$[s]$）：$a$是$s$中的一个成员；返回$(a, a)$
3. 坐标($[s, p]$)：$a$ = $s$ 中唯一的成员，$b$ = $p$ 中不属于 $s$ 的唯一成员；返回 $(a, b)$
:::

这对的编码是$2^s + 2^p$，当$b$接近64时，它的二进制位数超过$2^{63}$位。因此，包中的示例文件examples/F3/hfset里的`KPair`返回的是这对两个成员各自的编码，而不是这对本身的编码。

```go file=examples/F3/hfset/hfset.go region=pair
s := uint64(1) << a // the code of {a}
p := s | 1<<b       // the code of {a, b}
if p == s {
    return []uint64{s} // a = b, and the pair is {{a}}
}
return []uint64{s, p} // s < p, since p has the bit of s and one more bit
```

函数`Coords`把坐标读回来。它还检查输入是否是一个有序对：一个成员，且它含一个元素；或两个成员，一个含一个元素，一个含两个元素，且前者属于后者。

```go file=examples/F3/hfset/hfset.go region=coords
switch len(ms) {
case 1: // {{a}} is the pair (a, a)
    if Size(ms[0]) != 1 {
        return 0, 0, false
    }
    a = Members(ms[0])[0]
    return a, a, true
case 2: // {{a}, {a, b}} with a ≠ b
    s, p := ms[0], ms[1]
    if s > p {
        s, p = p, s
    }
    if Size(s) != 1 || Size(p) != 2 || s&p != s {
        return 0, 0, false
    }
    a = Members(s)[0]      // the first coordinate is in both members
    b = Members(p &^ s)[0] // the second coordinate is in {a, b} only
    return a, b, true
}
return 0, 0, false
```

包的测试对所有编码小于64的集合对（共$64 \cdot 64 = 4096$个）检查@thm:zrel-pair：4096个成员列表各不相同，且`Coords`返回每个有序对的两个坐标。

::: check chk:zrel-pairs
1. 只用花括号写出$(1, 1)$和$(0, \{1\})$，其中$0 = \emptyset$，$1 = \{\emptyset\}$。
2. 证明$(a, b) = \{\{b\}, \{a, b\}\}$当且仅当$a = b$。
3. $\{\{0\}, \{1\}\}$是一个有序对吗？用坐标的描述说明理由。
:::
