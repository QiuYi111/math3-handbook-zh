---
title: 词语
---

在群中，无论$a$和$b$是什么，乘积$a b a^{-1} a b^{-1} b^{-1} b a$等于$a^2$：消去$a^{-1} a$，然后消去$b b^{-1}$，再消去$b^{-1} b$。你也可以以另一种顺序消去，而@fig:pres-reduction展示了两种不同顺序最终都得到相同的词$a a$。本节证明最终结果与消去顺序无关。正是这个事实使得自由群成为可能。

::: figure fig:pres-reduction {fig=a3-pres-reduction width=0.95}
词$a b a^{-1} a b^{-1} b^{-1} b a$按两种顺序约化。(a) 每一步消去第一个字母与其逆构成的相邻对。(b) 每一步消去最后一对。两种顺序最终都得到$a a$。
:::

## 字母与词

我们使用形式符号，而不是群的元素。设$S$为一个集合。对每个$s \in S$，取一个新的符号$s^{-1}$，并令$S^{-1}$为这些符号的集合。字母是$S \cup S^{-1}$的元素。对于一个字母$x$，我们记$x^{-1}$为其配对符号：$s$的配对是$s^{-1}$，$s^{-1}$的配对是$s$。

::: definition def:pres-word (词)
设$S$为一个集合。$S$中的一个词是取自$S \cup S^{-1}$的有限字母序列$x_1 x_2 \cdots x_n$。数$n$是它的长度。长度为0的词是空词，记作$1$。两个词的乘积是把一个词接在另一个词后面得到的词。
:::

所以$a b^{-1} a$和$a a b^{-1}$是长度为3的不同词，$a b$与$b^{-1} a$的乘积是$a b b^{-1} a$。我们用$a^3$表示$a a a$，用$a^{-2}$表示$a^{-1} a^{-1}$。词$w = x_1 \cdots x_n$的逆是词$w^{-1} = x_n^{-1} \cdots x_1^{-1}$。

## 约简

::: definition def:pres-reduced (约简词)
如果一个词中没有任何字母紧挨着它的配对字母，即不包含$x x^{-1}$，它就是**约简词**。一次基本约简从词中删去一个这样的配对$x x^{-1}$。一个词$w$的约简形式，是从$w$出发，经过一系列基本约简得到的约简词。
:::

每次基本约简把词缩短2，所以至多经过$n/2$步就能得到约简词。选择不同的配对会得到不同的路径，如@fig:pres-reduction所示。定理说明所有路径最后都到达同一个词。

::: theorem thm:pres-reduced-unique (一个约简形式)
每个词有且仅有一个约简形式。
:::

::: proof
设$R$为约简词的集合。对每个字母$x$，定义映射$L_x : R \to R$如下。
$$ L_x(w) = \begin{cases} x w & \text{if } w \text{ does not start with } x^{-1}, \\ w' & \text{if } w = x^{-1} w' . \end{cases} $$
第一种情况中，$x w$是约简词，因为$w$是约简词，且它的首字母不是$x^{-1}$。第二种情况中，$w'$是约简词，因为它是$w$的一部分。所以$L_x$把$R$映射到$R$。

映射$L_x$和$L_{x^{-1}}$互为逆映射。取$w \in R$。若$w$以$x^{-1}$开头，就写作$w = x^{-1} w'$。那么$L_x(w) = w'$，而$w'$不以$x$开头，因为$w$是约简词。所以$L_{x^{-1}}(w') = x^{-1} w' = w$。若$w$不以$x^{-1}$开头，那么$L_x(w) = x w$以$x$开头，且$L_{x^{-1}}(x w) = w$。这就证明了$L_{x^{-1}} \circ L_x = \mathrm{id}$；用$x^{-1}$代替$x$做同样的论证，得到$L_x \circ L_{x^{-1}} = \mathrm{id}$。

对一个词$w = x_1 \cdots x_n$，令$L_w = L_{x_1} \circ \cdots \circ L_{x_n}$，其中$L_1 = \mathrm{id}$。一次基本约简删去某个$x x^{-1}$，而$L_x \circ L_{x^{-1}} = \mathrm{id}$，所以它不改变$L_w$。因此，对$w$的每个约简形式$r$，都有$L_w = L_r$。

最后，对约简词$r = y_1 \cdots y_m$，有$L_r(1) = r$。事实上，从右向左依次作用这些映射。先用$L_{y_m}(1) = y_m$。若$L_{y_{k+1}} \circ \cdots \circ L_{y_m}(1) = y_{k+1} \cdots y_m$，则因为$r$是约简词，有$y_{k+1} \neq y_k^{-1}$，所以$L_{y_k}$把$y_k$放在前面。因此，$w$的每个约简形式$r$都等于$L_w(1)$，所以$w$只有一个约简形式。
:::

我们用$\operatorname{red}(w)$表示$w$的约简形式。由此立刻得到两个结论。若$w$经过基本约简变成$w'$，则$\operatorname{red}(w) = \operatorname{red}(w')$。并且$\operatorname{red}(u v) = \operatorname{red}(\operatorname{red}(u) \operatorname{red}(v))$，因为可以先把两半分别约简，再继续约简。

## 用栈约简

你不必自己寻找配对。从左到右读这个词，把读过的字母保存在栈中。

::: algorithm alg:pres-reduce (自由约简)
输入一个词 $w = x_1 \cdots x_n$。输出：$\operatorname{red}(w)$。

1. 从一个空栈开始。
2. 对于$i = 1, \dots, n$：如果栈顶是$x_i^{-1}$，则将其移除。否则将$x_i$放在栈顶。
3. 返回栈，从底到顶读取。
:::

每一步栈中都是一个约简词：只有当新字母不是原栈顶字母的配对时，才会压到栈顶。每次删除都是对“栈中的字母后接未读字母”这个词做的一次基本约简。所以输出是$w$的一个约简形式；由@thm:pres-reduced-unique，它就是这个约简形式。这个算法需要$n$步。程序包`toddcoxeter`把字母写成非零整数，其中$-x$表示$x$的配对。

```go file=examples/A3/toddcoxeter/toddcoxeter.go region=reduce
var stack Word
for _, x := range w {
    if n := len(stack); n > 0 && stack[n-1] == -x {
        stack = stack[:n-1] // x cancels the letter on top
    } else {
        stack = append(stack, x)
    }
}
return stack
```

对@fig:pres-reduction中的词，栈先增长到$a b a^{-1}$，再缩短到$a b$，再缩短到$a$，然后增长到$a b^{-1}$，再次缩短到$a$，最后以$a a$结束。

::: check chk:pres-words
1. 约简$a b b^{-1} a^{-1} b$和$a^{-1} b a b^{-1} b a^{-1}$。
2. 证明：一个词和它的逆的约简形式互为逆。
3. 在字母$a, a^{-1}, b, b^{-1}$中，长度为2的约简词有多少个？
:::
