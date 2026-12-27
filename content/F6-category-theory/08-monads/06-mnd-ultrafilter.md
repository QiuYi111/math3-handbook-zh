---
title: 超滤子幺半群
---

一个列表是形式乘积，一个子集是形式并。一个超滤子是形式极限。本节在$\mathsf{Set}$上构造超滤子单子，并陈述Manes定理：它的代数是紧豪斯多夫空间。

## 函子与单位

回想一下，集合$X$上的超滤子是$X$上的一个滤子$\mathcal{U}$，它对每个$A \subseteq X$都包含$A$或$X \setminus A$（F3，@def:club-ultrafilter）。设$\beta X$是$X$上所有超滤子的集合。对映射$f \colon X \to Y$，令$\beta f(\mathcal{U}) = f(\mathcal{U}) = \{B \subseteq Y : f^{-1}(B) \in \mathcal{U}\}$；由@prop:fil-image-ultrafilter，它是一个超滤子。单位$\eta_X(x) = \{A \subseteq X : x \in A\}$把$x$映为它的主超滤子。

在有限集上，每个超滤子都是主的（@prop:club-finite-principal）。所以当$X$有限时，$\eta_X \colon X \to \beta X$是双射。@fig:mnd-ultrafilter展示了$3$个点上的$3$个超滤子。

::: figure fig:mnd-ultrafilter {fig=f6-mnd-ultrafilter width=0.95}
一个$3$元集$X$的超滤子就是它的主超滤子，所以$\beta X = X$。每个面板用哈斯图显示$X = \{a, b, c\}$的$8$个子集，其中某个超滤子的$4$个元素以颜色标出。左图：包含$a$的集合构成的超滤子。中图：$b$的。右图：$c$的。在$X$的$256$个子集族中，恰好有$3$个是超滤子，它们分别是$a$、$b$和$c$的主超滤子。程序列出满足以下条件的族：对有限交和超集封闭、不含$\varnothing$，并且对每个$A$都含$A$或其补集。
:::

在无限集上，补集为有限集的集合构成一个滤子。由超滤子引理（@thm:club-ultrafilter-exists），它包含在一个超滤子中，而这个超滤子不含有限集，所以它不是主的。因此$\beta \mathbb{N}$比$\mathbb{N}$大。程序包`monad`按@alg:mnd-ultrafilter列出$\{0, \dots, n - 1\}$上的超滤子。

::: algorithm alg:mnd-ultrafilter (有限集上的超滤子)
1. 对$X$的每个子集族$\mathcal{F}$
2. | 若$\varnothing \in \mathcal{F}$或$X \notin \mathcal{F}$，则拒绝$\mathcal{F}$
3. | 对每个$A \subseteq X$：拒绝$\mathcal{F}$，除非$A$和$X \setminus A$中恰好有一个属于$\mathcal{F}$
4. | 对每个$A, B \subseteq X$：若$A \in \mathcal{F}$、$A \subseteq B$和$B \notin \mathcal{F}$，或若$A, B \in \mathcal{F}$和$A \cap B \notin \mathcal{F}$，则拒绝$\mathcal{F}$
5. | 记录 $\mathcal{F}$
:::

::: lean alg:mnd-ultrafilter
:::

有$2^{2^n}$个子集族，每次检验需要$O(4^n)$步，所以程序在$n = 4$处停止。它恰好找到$n$个超滤子，全是主的。下面给出对其中一个族的一次检验，子集用位掩码表示。

```go file=examples/F6/monad/monad.go region=ultrafilter
ok := !in(0) && in(full)
for a := 0; a <= full && ok; a++ {
    if in(a) == in(full&^a) { // exactly one of A and X \ A
        ok = false
    }
    for b := 0; b <= full && ok; b++ {
        if in(a) && a&b == a && !in(b) { // upward closed
            ok = false
        }
        if in(a) && in(b) && !in(a&b) { // closed under ∩
            ok = false
        }
    }
}
```

## 乘法

对$A \subseteq X$，令$\widehat{A} = \{\mathcal{U} \in \beta X : A \in \mathcal{U}\}$。则$\widehat{A \cap B} = \widehat{A} \cap \widehat{B}$，$\widehat{X \setminus A} = \beta X \setminus \widehat{A}$和$\widehat{\varnothing} = \varnothing$。对$\beta X$上的超滤子$\mathfrak{U}$，令
$$ \mu_X(\mathfrak{U}) = \{A \subseteq X : \widehat{A} \in \mathfrak{U}\} . $$
$\widehat{A}$的三条规则表明$\mu_X(\mathfrak{U})$是$X$上的超滤子。单子的法则就是这些集合上的计算。

1. $\mu_X(\eta_{\beta X}(\mathcal{U})) = \{A : \mathcal{U} \in \widehat{A}\} = \mathcal{U}$.
2. $\eta_X^{-1}(\widehat{A}) = A$，所以 $\mu_X(\beta \eta_X(\mathcal{U})) = \{A : \eta_X^{-1}(\widehat{A}) \in \mathcal{U}\} = \mathcal{U}$。
3. $\mu_X^{-1}(\widehat{A})$是具有$\widehat{A} \in \mathfrak{U}$的$\mathfrak{U}$的集合，也就是$\widehat{\widehat{A}}$集合中的$\beta \beta X$。因此，$\mu_X(\beta \mu_X(\mathfrak{W}))$和$\mu_X(\mu_{\beta X}(\mathfrak{W}))$都是$\{A : \widehat{\widehat{A}} \in \mathfrak{W}\}$。

自然性以同样的方式由$(\beta f)^{-1}(\widehat{B}) = \widehat{f^{-1}(B)}$推出。这就是超滤子单子。

## 曼斯定理

在紧致豪斯多夫空间 $X$ 中，每个超滤子 $\mathcal{U}$ 都收敛（@thm:fil-compact-ultrafilters），且至多有一个极限（@thm:fil-closure-filters）。记 $\lim \mathcal{U}$ 为该极限。

::: theorem thm:mnd-manes (曼斯)
设$X$为一个紧致豪斯多夫空间。则$(X, \lim)$是超滤子单子的代数，且每个紧致豪斯多夫空间之间的连续映射都是代数间的态射。反之，每个代数$(X, a)$都恰好来源于$X$上的一个紧致豪斯多夫拓扑，且每个代数间的态射都是连续的。因此，超滤子单子的Eilenberg-Moore范畴与$\mathsf{CHaus}$同构。
:::

::: proof
我们证明前两个命题，而@exr:mnd-manes说明了其逆命题。设$a = \lim$。$x$的主超滤子包含每个$x$的邻域，因此它收敛于$x$，且$a \circ \eta_X = 1$。

设$\mathfrak{U}$是定义在$\beta X$上的超滤子，且设$y = a(\beta a(\mathfrak{U}))$。设$V$为一个开集，且满足$y \in V$。由于$\beta a(\mathfrak{U})$收敛于$y$，集合$a^{-1}(V) = \{\mathcal{F} : \lim \mathcal{F} \in V\}$属于$\mathfrak{U}$。若$\lim \mathcal{F} \in V$，则$V \in \mathcal{F}$，因为$V$是开集。所以$a^{-1}(V) \subseteq \widehat{V}$，且$\widehat{V} \in \mathfrak{U}$。这说明$V \in \mu_X(\mathfrak{U})$。因此$\mu_X(\mathfrak{U})$收敛于$y$，且$a(\mu_X(\mathfrak{U})) = y$由极限的唯一性得出。这是结合律。

设$f \colon X \to Y$连续。若$\mathcal{U}$收敛于$x$，则$f(\mathcal{U})$收敛于$f(x)$（@thm:fil-closure-filters）。所以$f(\lim \mathcal{U}) = \lim \beta f(\mathcal{U})$，说明$f$是代数的态射。
:::

::: lean thm:mnd-manes
:::

有三个实例如下。

1. 有限离散空间是紧致豪斯多夫空间。这里$\beta X = X$和结构映射是$\eta_X$的逆。
2. 在$[0, 1]$中，包含每个$n$对应集合$[0, 1/n)$的超滤子趋于$0$。结构映射选取极限，如同序列选取其极限。
3. 自由代数$(\beta X, \mu_X)$是离散空间$X$的石陶-切赫紧化，其开集基为$\widehat{A}$。对于有限$X$，它是$X$。

遗忘函子 $\mathsf{CHaus} \to \mathsf{Set}$ 是包含到 $\mathsf{Top}$ 后接 $U$。两者都有左伴随（@prop:aft-stone-cech, @prop:adj-discrete-indiscrete），因此该函子也有左伴随（@prop:adj-compose）。它的单调是超滤子单调（@exr:mnd-chaus），因此根据 Manes 定理，该函子是单调的。所以紧豪斯多夫空间是一个带有单个无限元运算（极限为超滤子）的集合，满足两个公理。

::: check chk:mnd-ultrafilter
1. 对于$X = \{a, b\}$和$A = \{a\}$，$\widehat{A} \subseteq \beta X$是什么？
2. 为什么$\mathbb{N}$上不包含所有补集为有限的集合的超滤子会出现在$\eta_{\mathbb{N}}$的值域中？
3. $(0, 1]$是 Hausdorff 空间。找出一个在该空间上没有极限的超滤子。
:::
