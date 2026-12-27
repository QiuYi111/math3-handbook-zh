---
title: 像与原像
---

"函数把元素对应到元素，也把集合对应到集合：我们可以对定义域的某个子集中的每个元素应用$f$，并收集所得的值。我们还可以反过来，从陪域的一个子集出发，找出定义域中映到它的那些元素。本节定义这两种运算，并说明它们保持哪些集合运算规律。"

## 一个集合的像

::: definition def:fun-image ("像")
设$f \colon A \to B$，设$S \subseteq A$。$S$在$f$下的**像**是集合
$$ f(S) = \{f(s) \mid s \in S\} = \{b \in B \mid b = f(s) \text{ for some } s \in S\} . $$
:::

所以@def:fun-range的值域是整个定义域的像$f(A)$。换句话说，$b \in f(S)$表示$S$中的某个元素映射到$b$。要证明$b \in f(S)$，你只需指出这样一个元素。

::: example ex:fun-image-square (平方映射的像)
设 $f \colon \mathbb{R} \to \mathbb{R}$, $f(x) = x^2$。

1. $f(\{-1, 1, 2\}) = \{1, 4\}$。两个元素$-1$和$1$得到同一个值，这个像只把这个值列一次。
2. $f([-1, 2]) = [0, 4]$。每个满足$-1 \leq x \leq 2$的值$x^2$都属于$[0, 4]$。反过来，每个$y \in [0, 4]$都可写成$f(\sqrt{y})$，并且$\sqrt{y} \in [0, 2] \subseteq [-1, 2]$。
3. $f([1, 3]) = [1, 9]$，但$f([-3, -1] \cup [1, 3])$也是$[1, 9]$。
:::

第二部分是@fig:image-preimage的左图。区间的像不一定以你可能猜到的端点为端点：$[-1, 2]$的两个端点映射到$1$和$4$，但像从0开始，0就是$x = 0$处的值。

## 集合的原像

::: definition def:preimage (原像)
设 $f \colon A \to B$，且设 $T \subseteq B$。$T$在$f$下的**原像**是集合
$$ f^{-1}(T) = \{a \in A \mid f(a) \in T\} . $$
:::

换句话说，$a \in f^{-1}(T)$表示$f(a) \in T$。处理原像时，只需要这一句。它把关于$a$和$f^{-1}(T)$的陈述变成关于$f(a)$和$T$的陈述。

::: example ex:fun-preimage-square (平方运算下的原像)
再设$f(x) = x^2$的定义域为$\mathbb{R}$。

1. $f^{-1}(\{4\}) = \{-2, 2\}$且$f^{-1}(\{0\}) = \{0\}$。
2. $f^{-1}(\{-1\}) = \varnothing$，因为实数的平方不可能为负。
3. $f^{-1}([1, 4]) = [-2, -1] \cup [1, 2]$，因为$1 \leq x^2 \leq 4$恰好当$1 \leq \lvert x \rvert \leq 2$成立时成立。
:::

@fig:image-preimage把两个操作放在一起对比。求像时，从横轴出发，向上到曲线，再横向到纵轴。求原像时，方向相反。

::: figure fig:image-preimage {fig=f1-image-preimage width=0.95}
函数$f(x) = x^2$。(a) $[-1, 2]$在$x$轴上的像，是$y$轴上的$[0, 4]$。(b) $[1, 4]$在$y$轴上的原像，由$x$轴上的两个区间组成。
:::

::: pitfall pit:fun-preimage-notation
$f^{-1}(T)$这个符号并不表示$f$有反函数。平方函数在$\mathbb{R}$上没有反函数，因为$-2$和$2$的平方相同，但$\mathbb{R}$的每个子集都有原像。把$f^{-1}(T)$读成一个整体：“由$f$映射到$T$的元素组成的集合”。括号里是一个集合，不是一个元素。当$f$有反函数时，@sec:inverse-functions表明两种读法得到同一个集合。
:::

## 原像保持集合的运算

原像的性质比像好。原因就是“$a \in f^{-1}(T)$表示$f(a) \in T$”这一句：它把关于$f(a)$的陈述中的每个“且”“或”“非”，原样带到关于$a$的陈述中。

::: proposition prop:preimage-laws (原像的运算法则)
设 $f \colon A \to B$，设 $T$ 和 $U$ 是 $B$ 的子集。则

1. $f^{-1}(T \cup U) = f^{-1}(T) \cup f^{-1}(U)$;
2. $f^{-1}(T \cap U) = f^{-1}(T) \cap f^{-1}(U)$;
3. $f^{-1}(B \setminus T) = A \setminus f^{-1}(T)$;
4. 如果 $T \subseteq U$，那么 $f^{-1}(T) \subseteq f^{-1}(U)$。
:::

::: proof
我们通过一系列等价命题来证明第1部分，如@sec:set-algebra所示。对于每一个$a \in A$，
$$ \begin{aligned} a \in f^{-1}(T \cup U) &\iff f(a) \in T \cup U \iff f(a) \in T \text{ or } f(a) \in U \\ &\iff a \in f^{-1}(T) \text{ or } a \in f^{-1}(U) . \end{aligned} $$
最后一条说明了$a \in f^{-1}(T) \cup f^{-1}(U)$。因此，两个集合有相同的元素。第二部分将“或”换成“且”即可。第三部分中，$a \in f^{-1}(B \setminus T)$意味着$f(a) \notin T$，这意味着$a \notin f^{-1}(T)$。第四部分中，设$a \in f^{-1}(T)$，则$f(a) \in T \subseteq U$，所以$a \in f^{-1}(U)$。
:::

::: lean prop:preimage-laws
:::

同样的证明适用于整个集合族：$\bigcup_{i} T_i$的原像为$\bigcup_{i} f^{-1}(T_i)$，且对交集也成立（@exr:fun-preimage-operations）。

## 像不保持交集

由同样的道理，像保持并集：$f(S \cup S') = f(S) \cup f(S')$。但像不保持交集。

::: example ex:fun-image-intersection (交集的像)
设$f(x) = x^2$在$\mathbb{R}$，$S = \{-1\}$和$S' = \{1\}$。则$S \cap S' = \varnothing$，所以$f(S \cap S') = \varnothing$。但$f(S) = f(S') = \{1\}$，所以$f(S) \cap f(S') = \{1\}$。
:::

问题出在有两个元素取同一个值。一般只有一个包含关系成立：$f(S \cap S') \subseteq f(S) \cap f(S')$。而@exr:fun-image-intersection表明，对所有集合都成立等号，当且仅当函数是@sec:injective-surjective中的单射。

## 先取原像再取像，以及反过来

如果我们先取一个原像，再取它的像，或者反过来呢？

::: proposition prop:fun-image-preimage (原像的像，像的原像)
设 $f \colon A \to B$、$S \subseteq A$ 和 $T \subseteq B$。则
$$ f(f^{-1}(T)) \subseteq T \qquad\text{and}\qquad S \subseteq f^{-1}(f(S)) . $$
:::

::: proof
设 $b \in f(f^{-1}(T))$。则 $b = f(a)$对某个 $a \in f^{-1}(T)$成立。这意味着 $f(a) \in T$，所以 $b \in T$。对于第二个包含关系，设 $s \in S$。则 $f(s) \in f(S)$，这意味着 $s \in f^{-1}(f(S))$。
:::

这两个包含关系都可能是真包含。对于$f(x) = x^2$在$\mathbb{R}$中，取$T = [-1, 1]$。则$f^{-1}(T) = [-1, 1]$，且$f(f^{-1}(T)) = [0, 1] \neq T$：$T$的负部不在值域内。取$S = [0, 1]$。则$f(S) = [0, 1]$，且$f^{-1}(f(S)) = [-1, 1] \neq S$：原像使具有相同平方的负数重新出现。

::: check chk:fun-images
1. 设$f \colon \{1, 2, 3, 4\} \to \{a, b, c\}$，其中$f(1) = a$、$f(2) = b$、$f(3) = a$和$f(4) = a$。求$f(\{1, 2\})$、$f^{-1}(\{a\})$、$f^{-1}(\{c\})$和$f^{-1}(\{b, c\})$。
2. 对于$g(x) = 2x + 1$中的$\mathbb{R}$，求$g([0, 1])$和$g^{-1}([0, 1])$。
3. 证明对每个函数 $f \colon A \to B$都成立 $f^{-1}(B) = A$。
:::
