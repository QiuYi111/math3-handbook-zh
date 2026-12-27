---
title: 长正合序列
---

## 定理

本节中$\mathcal{A}$是一个阿贝尔范畴。复合的短正合序列在每一维上都是精确的，由@prop:chcx-abelian可知。

::: theorem thm:lexh-long-exact (长正合序列)
设$0 \to A \xrightarrow{f} B \xrightarrow{g} C \to 0$是$\mathcal{A}$中复形的短正合序列。存在态射$\delta\colon H^i(C) \to H^{i+1}(A)$，使得该序列
$$ \cdots \to H^i(A) \xrightarrow{H^i(f)} H^i(B) \xrightarrow{H^i(g)} H^i(C) \xrightarrow{\ \delta\ } H^{i+1}(A) \xrightarrow{H^{i+1}(f)} H^{i+1}(B) \to \cdots $$ {#eq:lexh-long-exact}
是精确的。它是**长上同调序列**，而$\delta$是它的*连接态射*。
:::

::: proof
对于一个复数$X$，微分$d^i$诱导了一个态射$\bar d_X\colon X^i/B^i(X) \to Z^{i+1}(X)$。由@eq:chcx-four-term可知，其核是$H^i(X)$，余核是$H^{i+1}(X)$。考虑该图
$$ \begin{array}{ccccccccc} & & A^i/B^i(A) & \to & B^i/B^i(B) & \to & C^i/B^i(C) & \to & 0 \\ & & \downarrow \bar d_A & & \downarrow \bar d_B & & \downarrow \bar d_C & & \\ 0 & \to & Z^{i+1}(A) & \to & Z^{i+1}(B) & \to & Z^{i+1}(C) & & \end{array} $$ {#eq:lexh-diagram}
它可交换，因为$f$和$g$是复形的态射。上行由三个态射$d^{i-1}$的余核构成，下行由三个态射$d^{i+1}$的核构成。因此各行精确，由@eq:chcx-snake在微分$d^{i-1}$和$d^{i+1}$处的两端性质保证。此处上行以$0$结束，因为$g$在度$i$处是满射；下行以$0$开始，因为$f$在度$i + 1$处是单射。现在@thm:chcx-snake对@eq:lexh-diagram给出@eq:lexh-long-exact中从$H^i(A)$到$H^{i+1}(C)$的部分及其精确性。$i$和$i + 1$的部分在三个项上重叠，其间有相同的态射。@eq:lexh-long-exact的每一项都是这些部分中的一个内项。
:::

::: lean thm:lexh-long-exact
:::

## 连接态射的公式

要计算，我们需要将$\delta$用上同调余循环表示。一个态射$c\colon X \to C^i$到$dc = 0$具有一个类$[c]\colon X \to H^i(C)$。在覆盖下，每一个态射$X \to H^i(C)$都具有这种形式，因为$Z^i(C) \to H^i(C)$是满射。

::: proposition prop:lexh-delta-formula (关于上合循环的连接态射) {lean="none: the proof is long and is left to a later pass"}
设$c\colon X \to C^i$满足$dc = 0$。设$p\colon Y \to X$为一个覆盖，且$b\colon Y \to B^i$和$a\colon Y \to A^{i+1}$满足
$$ gb = cp, \qquad fa = db . $$ {#eq:lexh-chase}
然后 $da = 0$ 和 $\delta[c]p = [a]$。对每一个 $c$，都存在这样的 $p$、$b$ 和 $a$，这些方程确定了 $\delta$。
:::

::: proof
首先，$fda = dfa = d^2b = 0$ 和 $f$ 是单态的，因此是 $da = 0$。$b$ 在 $B^i/B^i(B)$ 中的类传递到 $cp$ 在 $C^i/B^i(C)$ 中的类，而 $\bar d_B$ 将其传递到 $db = fa$。因此，$b$ 的类和态射 $a\colon Y \to Z^{i+1}(A)$ 满足 @eq:chcx-snake-rule 对 @eq:lexh-diagram 的假设，根据规则，得到 $\delta[c]p = [a]$。

由于$g$是满射，由@prop:chcx-covers可知$p$和$b$存在。然后得到$gdb = dcp = 0$，因此$db = fa$对唯一的$a$成立。最后，设$\delta'$满足相同的方程。则$\delta'$和$\delta$在$[c]$上覆盖后一致，对每一个$c$都成立。取$c$为$Z^i(C)$的包含关系。其类是满射，所以$\delta' = \delta$成立。
:::

在一个模的范畴中，$X$是$R$，无需覆盖。一个上循环$c \in C^i$可以提升到某个$b \in B^i$，其微分$db$来自唯一的$a \in A^{i+1}$，并且$\delta[c] = [a]$。@fig:lexh-zigzag展示了这条路径。其中没有符号。

::: figure fig:lexh-zigzag {fig=a10-lexh-zigzag width=0.95}
连接态射的路径：从$C^i$中的上同调循环$c$出发，回到$b$，向下到$db$，再返回到$A^{i+1}$中的$a$。$a$的类是$\delta[c]$。
:::

::: example ex:lexh-chase (一场完整的追击)
将精确序列$0 \to \mathbb{Z}/2 \xrightarrow{2} \mathbb{Z}/4 \to \mathbb{Z}/2 \to 0$与在度数$0$和$1$处的复形$\mathbb{Z} \xrightarrow{2} \mathbb{Z}$张量乘。这三个复形是
$$ A\colon \mathbb{Z}/2 \xrightarrow{0} \mathbb{Z}/2, \qquad B\colon \mathbb{Z}/4 \xrightarrow{2} \mathbb{Z}/4, \qquad C\colon \mathbb{Z}/2 \xrightarrow{0} \mathbb{Z}/2 , $$
在度数上，同时拥有$f(1) = 2$和$g(1) = 1$。我们得到$H^0(B) = \{0, 2\}$和$H^1(B) = (\mathbb{Z}/4)/\{0, 2\}$，其余四组是$\mathbb{Z}/2$。因此，所有六组的阶都是$2$。

对于$\delta$，取$c = 1$在$C^0$中。它提升到$b = 1$在$\mathbb{Z}/4$中，然后是$db = 2$，再是$2 = f(1)$。所以$a = 1$和$\delta$是一个同构。借助提升$b = 3$，我们得到$db = 6 = 2$，以及相同的类。$H^0(f)$将$1$映射到$2$，因此它是同构，且$H^0(g)$将$2$映射到$0$。$H^1(f)$将$1$映射到$2$的类，即$0$，且$H^1(g)$是同构。每个映射的核是前一个映射的像。
:::

## 自然性

::: proposition prop:lexh-natural (自然性)
设$(\alpha, \beta, \gamma)$是从复流形的短正合序列$0 \to A \to B \to C \to 0$到另一个复流形$0 \to A' \to B' \to C' \to 0$的态射。则
$$ \delta' H^i(\gamma) = H^{i+1}(\alpha)\, \delta , $$
所以两个长正合序列以及三个族$H(\alpha)$、$H(\beta)$、$H(\gamma)$构成一个交换图。
:::

::: lean prop:lexh-natural
:::

@exr:lexh-natural要求证明。借助五项引理（@thm:chcx-five），它给出我们经常使用的规则：如果$\alpha$、$\beta$和$\gamma$中的两项是准同构，那么第三项（@exr:lexh-two-of-three）也是准同构。

## 连接态射的矩阵

对于有限维向量空间的复合，追逐属于线性代数。

::: algorithm alg:lexh-delta (连接态射的矩阵)
一个有限维向量空间在域上的有界复形的短正合序列，以矩阵形式表示，并给定一个次数 $i$。输出：$\delta\colon H^i(C) \to H^{i+1}(A)$的矩阵。

1. 找出 $c_1, \dots, c_m$ 关于 $C$ 的上合循环，其类构成 $H^i(C)$ 的一组基，以及 $a_1, \dots, a_n$ 关于 $A$ 的上合循环，其类构成 $H^{i+1}(A)$ 的一组基。
2. 对于每一个$j$，解$gb = c_j$，然后$fa = db$。
3. 将$a$表示为$a_1, \dots, a_n$与$d_A^i$的列的线性组合。$a_1, \dots, a_n$的系数是结果的第$j$列。
:::

```go file=examples/A10/lexh/lexh.go region=delta
for j, c := range basisC {
    b, _ := Solve(s.G[i], c, p)
    a, _ := Solve(s.F[i+1], Apply(s.B.D(i), b, p), p)
    x, _ := Solve(columns(basisA, s.A.D(i), s.A.Dim(i+1)), a, p)
    for r := range basisA {
        delta[r][j] = x[r]
    }
}
```

这个包在$\mathbb{F}_p$上运作。它的测试检查@eq:lexh-long-exact对于$500$个随机的短正合序列。

::: check chk:lexh-sequence
1. 在@prop:lexh-delta-formula中，令$c = gb$满足$db = 0$。$\delta[c]$是什么？
2. 假设 $H^i(B) = 0$ 对所有 $i$ 成立。关于 $H^i(C)$ 和 $H^{i+1}(A)$，长正合序列说明了什么？
3. 在@ex:lexh-chase中，将复数$\mathbb{Z} \xrightarrow{2} \mathbb{Z}$替换为$\mathbb{Z} \xrightarrow{1} \mathbb{Z}$。$\delta$是什么？
:::
