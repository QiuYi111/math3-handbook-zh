---
title: 古德斯坦定理
---

本节回到章节开头提到的那些数。它们的规则仅使用自然数，但证明它们能达到$0$时，需要用到小于$\varepsilon_0$的序数。

## 遗传记号

固定自然数$b \ge 2$。要把$n$写成*遗传$b$进制表示*，先把它写成$b$进制形式$n = b^{e_1} \cdot d_1 + \dots + b^{e_k} \cdot d_k$，其中$e_1 > \dots > e_k$，各位数字$0 < d_i < b$，再用同样的方法把每个指数$e_i$写成遗传$b$进制表示。由$e < b^e \le n$，指数小于$n$，所以这个过程会终止。例如，在2进制中，

$$
35 = 2^5 + 2 + 1 = 2^{2^2 + 1} + 2 + 1 .
$$

两种运算作用于这种记号。*提升*$B_b(n)$把每个$b$换成$b + 1$，再求值。*序数*$o_b(n)$把每个$b$换成$\omega$：

$$
B_2(35) = 3^{3^3 + 1} + 3 + 1 , \qquad o_2(35) = \omega^{\omega^\omega + 1} + \omega + 1 .
$$

用符号表示，$B_b(0) = o_b(0) = 0$；对按上面写出的$n$，

$$
B_b(n) = \sum_i (b + 1)^{B_b(e_i)} \cdot d_i , \qquad o_b(n) = \sum_i \omega^{o_b(e_i)} \cdot d_i .
$$ {#eq:oar-bump}

@fig:oar-hereditary-base展示了对35作提升，相当于在一棵树上改变标签。

::: figure fig:oar-hereditary-base {fig=f3-oar-hereditary-base width=0.95}
从2进制到3进制的提升。$35 = 2^{2^2 + 1} + 2 + 1$的遗传2进制表示树保持不变，只有每个节点处的底数改变。按2进制读，这棵树是35。按3进制读，它是$3^{28} + 4$，约为$2.3 \cdot 10^{13}$。按$\omega$读，它是序数$\omega^{\omega^\omega + 1} + \omega + 1$。
:::

::: lemma lem:oar-hereditary (一个符号的序数)
设 $b \ge 2$。

1. 如果$m < n$，那么$o_b(m) < o_b(n)$，且$B_b(m) < B_b(n)$。
2. $B_b(n)$的遗传$(b + 1)$进制表示，就是把$n$的表示中的$b$换成$b + 1$。所以$o_{b + 1}(B_b(n)) = o_b(n)$。
:::

::: proof
1. 我们对$n$作强归纳。按@def:oar-normal-form的意义，$n$的$b$进制表示就是它的$b$进制正规形式，而@prop:oar-normal-compare的证明对每个底数$b \ge 2$都成立。所以$m < n$当且仅当$m$和$n$的表示满足该命题的两种情况之一。由归纳假设，$o_b$和$B_b$保持指数的顺序，而这些指数都小于$n$。所以$m$和$n$的表示@eq:oar-bump在底数$\omega$和底数$b + 1$下满足同一种情况。由于它们的各位数字都小于$b < b + 1 < \omega$，这些表示是正规形式，于是@prop:oar-normal-compare给出结论。
2. 由第1部分，@eq:oar-bump中的指数$B_b(e_i)$严格递减，各位数字$d_i$小于$b + 1$。所以这个和是$B_b(n)$的$(b + 1)$进制正规形式。对$n$归纳，每个指数$B_b(e_i)$的表示就是把$e_i$的表示中的$b$换成$b + 1$。把底数读作$\omega$，得$o_{b + 1}(B_b(n)) = o_b(n)$。
:::

## 古德斯坦序列

::: definition def:oar-goodstein (古德斯坦序列)
自然数$n$的*古德斯坦序列*是$g_0, g_1, g_2, \dots$，其中$g_0 = n$且

$$
g_{k + 1} = \begin{cases} B_{k + 2}(g_k) - 1 & \text{if } g_k > 0, \\ 0 & \text{if } g_k = 0. \end{cases}
$$

于是第$k$项用$k + 2$进制写出，提升到$k + 3$进制，再减一。
:::

::: example ex:oar-goodstein (两个数列)
1. 对$n = 3$：$3 = 2 + 1$用2进制写。提升后得$3 + 1 = 4$，所以$g_1 = 3$。用3进制，$3 = 3^1$，提升后得$4$，所以$g_2 = 3$。在4进制中，$3$是一个数字，序列继续为$3, 2, 1, 0$。所以序列是$3, 3, 3, 2, 1, 0$，经过5步到达$0$。各序数为$\omega + 1$、$\omega$、$3$、$2$、$1$、$0$。
2. 对于$n = 4$：$4 = 2^2$，其序数为$\omega^\omega$。然后$g_1 = 3^3 - 1 = 26 = 3^2 \cdot 2 + 3 \cdot 2 + 2$，序数为$\omega^2 \cdot 2 + \omega \cdot 2 + 2$。接下来的项是$41 = 4^2 \cdot 2 + 4 \cdot 2 + 1$、$60 = 5^2 \cdot 2 + 5 \cdot 2$、$83 = 6^2 \cdot 2 + 6 + 5$和$109 = 7^2 \cdot 2 + 7 + 4$。它们的序数$\omega^2 \cdot 2 + \omega \cdot 2 + 1$、$\omega^2 \cdot 2 + \omega \cdot 2$、$\omega^2 \cdot 2 + \omega + 5$和$\omega^2 \cdot 2 + \omega + 4$在每一步都相应地出现。
:::

::: theorem thm:oar-goodstein (Goodstein定理)
每一列好斯泰因序列都会达到 $0$。
:::

::: proof
设$o_k = o_{k + 2}(g_k)$，即第$k$项在自身进制下的序数。每个$o_k$都是有限树，因此$o_k < \varepsilon_0$由@prop:oar-epsilon-zero得出。假设$g_k > 0$，并令$b = k + 2$。则$g_{k + 1} = B_b(g_k) - 1 < B_b(g_k)$，所以由@lem:oar-hereditary得证。

$$
o_{k + 1} = o_{b + 1}(g_{k + 1}) < o_{b + 1}(B_b(g_k)) = o_b(g_k) = o_k .
$$

所以，只要各项为正，序数严格递减。一个严格递减的序数序列是有限的，由@prop:wo-basic-facts可知。因此，某个项$g_k$是$0$。
:::

凸起使数值增大，但不改变树的结构。减法则使树略微降低，且这些树是良序的。对于$n = 4$，数值持续增长很长时间：第一个等于$0$的项是$g_k$与$k = 3 \cdot 2^{402653211} - 3$[@oeisa056193]。@fig:oar-goodstein-growth显示了起始情况。

::: figure fig:oar-goodstein-growth {fig=f3-oar-goodstein-growth width=0.9}
4的Goodstein序列前40项的对数尺度图。在这些步骤中，各项均递增。序列达到峰值远超图示范围，之后才下降到$0$。
:::

::: algorithm alg:oar-goodstein (好斯泰因步骤)
1. 一个项 $g > 0$ 和它的底数 $b$
2. 将$g$写成以$b$为底数的遗传进制表示，作为一棵树$T$。
3. 将$b + 1$代入$b$，求出$T$的值；称该值为$h$。
4. 返回 $h - 1$，下一个项，以基 $b + 1$表示
:::

Go 函数`GoodsteinStep`构建树结构，使用`Hereditary`返回序数$o_b(g)$，以包的形式呈现，并用`Eval`在基数$b + 1$下进行求值。数值增长迅速，因此采用包`math/big`中的类型`*big.Int`：

```go file=examples/F3/cnf/cnf.go region=goodstein
if n.Sign() == 0 {
    return new(big.Int)
}
bumped := Eval(Hereditary(n, b), big.NewInt(b+1))
return bumped.Sub(bumped, big.NewInt(1))
```

这些测试验证了3的序列是$3, 3, 3, 2, 1, 0$，4的序列从$4, 26, 41, 60, 83, 109$开始，并且序数`Hereditary(g, b)`严格递减，这一性质对3、4和5的序列都成立。

## 皮亚诺算术无法证明的内容

古德斯坦定理的陈述只涉及自然数：对每个$n$，存在一个$k$，满足$g_k = 0$。Kirby 和 Paris 于1982年证明，该命题无法在皮亚诺算术中证明，皮亚诺算术是包含归纳法[@kirby1982]的自然数一阶理论。我们陈述这一结果，但不证明；F2部分讨论一阶理论及其模型。因此，该定理的每个证明都必须使用超出在$\mathbb{N}$上归纳的内容。上述证明使用了小于$\varepsilon_0$的序数的良序性。

::: check chk:oar-goodstein
1. 将$100$写成以$3$为底的遗传进制表示，并给出$o_3(100)$和$B_3(100)$。
2. 计算$2$的高德斯坦序列，并给出每项对应的序数。
3. 在4的序列中，项$g_3 = 60$的序数为$\omega^2 \cdot 2 + \omega \cdot 2$，是极限序数。$g_4$在六进制下是多少？哪个数位替代了$\omega$项的位置？
:::
