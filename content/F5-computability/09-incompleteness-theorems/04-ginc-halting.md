---
title: 来自停机问题的不完备性
---

每个$e \in K$都给出一个真的$\Sigma_1$句子$\kappa(\bar{e})$，而$\mathsf{Q}$证明了它。如果一个一致的、公理为可枚举的理论$T \supseteq \mathsf{Q}$也证明了每个$e \notin K$对应的$\neg \kappa(\bar{e})$，那么通过搜索它的定理就能判定$K$。@fig:ginc-halting-to-theory说明了这一论证。它立即给出不完备性，但只对定理为真的理论有效。下面克莱尼的证明只需一致性，并使用了第8章的不可分离集合。

::: figure fig:ginc-halting-to-theory {fig=f5-ginc-halting-to-theory width=1.0}
对每个$e \in K$，句子$\kappa(\bar{e})$都是$\mathsf{Q}$的定理。一个一致的理论$T$如果也证明了每个$e \notin K$对应的$\neg \kappa(\bar{e})$，就能判定$K$：列出它的定理，等待$\kappa(\bar{e})$或$\neg \kappa(\bar{e})$出现。所以$T$留下了一些$\neg \kappa(\bar{e})$未被证明。
:::

## 证人之间的竞赛

句子$\kappa(\bar{e})$为真时可证明，但为假时$\mathsf{Q}$不一定能反驳它。罗瑟的办法对两个不相交的可枚举集弥补了这一点：把一个集合的证人与另一个集合的证人比较，让较小的那个获胜。

::: proposition prop:ginc-rosser (罗瑟的比较) {lean="none: Mathlib has no proof system for first order logic"}
设$A, B \subseteq \mathbb{N}$为不相交的可枚举集。存在一个公式$\alpha(x)$，使得$\mathsf{Q} \vdash \alpha(\bar{e})$对每个$e \in A$成立，且$\mathsf{Q} \vdash \neg \alpha(\bar{e})$对每个$e \in B$成立。
:::

::: proof
由@thm:ginc-ce-sigma-one，并像证明@thm:ginc-representability时那样对量词块作有界化，$A$和$B$由$\exists w \, \theta_A(x, w)$和$\exists w \, \theta_B(x, w)$定义，其中$\theta_A$和$\theta_B$是有界的。设
$$ \alpha(x) = \exists w \, \bigl( \theta_A(x, w) \wedge \forall z \, (z \preceq w \to \neg \theta_B(x, z)) \bigr) . $$
设$e \in A$，证人为$n$。由于$e \notin B$，每个$\theta_B(\bar{e}, \bar{j})$都为假，$\mathsf{Q}$反驳了它。借助@lem:ginc-order，这给出$\mathsf{Q} \vdash \alpha(\bar{e})$，证人为$\bar{n}$。设$e \in B$，证人为$n$，并设$\alpha(\bar{e})$在$\mathsf{Q}$的一个模型中成立，证人为$a$。若$\bar{n} \preceq a$，则$\neg \theta_B(\bar{e}, \bar{n})$，但$\mathsf{Q}$证明了$\theta_B(\bar{e}, \bar{n})$。若$a \preceq \bar{n}$，则由@lem:ginc-order得$a = \bar{j}$，而$\theta_A(\bar{e}, \bar{j})$为假，因为$e \notin A$。所以$\mathsf{Q} \vdash \neg \alpha(\bar{e})$。
:::

## 克莱尼定理

::: theorem thm:ginc-undecidable (克莱尼) {lean="none: Mathlib has no proof system for first order logic"}
$\mathcal{L}_A$的句子中，没有可判定集合既包含$\mathsf{Q}$的所有定理，又不含$\mathsf{Q}$所反驳的任何句子。因此：

1. 没有程序能判定一个一致理论$T \supseteq \mathsf{Q}$在$\mathcal{L}_A$中的定理；
2. 每个一致且公理集为可枚举的理论$T \supseteq \mathsf{Q}$都是不完全的。
:::

::: proof
设$A = \{ e : \varphi_e(e) = 0 \}$和$B = \{ e : \varphi_e(e) = 1 \}$，它们可枚举、互不相交且递归不可分离（@thm:cenum-inseparable）。从@prop:ginc-rosser中取$\alpha$。假设一个可判定的句子集合$C$包含$\mathsf{Q}$的定理，且不含$\mathsf{Q}$所反驳的任何句子。则$\{ e : \alpha(\bar{e}) \in C \}$是可判定的。它包含$A$，且与$B$不交，因为对$e \in B$而言，$\mathsf{Q}$反驳$\alpha(\bar{e})$。这与不可分离性矛盾。

第一部分中，$T$的定理构成这样的集合$C$：如果$\mathsf{Q} \vdash \neg \sigma$且$T \vdash \sigma$，则$T$不一致。第二部分中，具有可枚举公理的完备理论是可判定的（@prop:cenum-complete-decidable），而第一部分禁止了这种情况。
:::

第2部分是罗瑟形式的第一不完备性定理（@cor:inc-rosser）：只需一致性，无需像@thm:inc-first中那样要求$\omega$-一致性。第1部分是@cor:inc-church的第1部分。

证明说明存在未决句，而一场竞赛把它变成一个句子。设$T$如第2部分那样，把$\alpha(\bar{e})$记作$\sigma_e$。

::: algorithm alg:ginc-rosser (罗瑟的竞赛)
输入一个数 $e$。输出 $1$ 或 $0$，或无输出。

1. 对于$s = 0, 1, 2, \dots$：列出$T$的前$s$个阶段的定理（@thm:cenum-theories）。
2. 如果$\sigma_e$被列出，输出$1$。如果$\neg \sigma_e$被列出，输出$0$。如果两者都在第$s$阶段出现，输出$1$。
:::

设$g$是@alg:ginc-rosser的部分函数，$r$是它的一个下标。若$T \vdash \sigma_r$，则竞赛输出$1$，因为$T$从不证明$\neg \sigma_r$。于是$\varphi_r(r) = 1$，所以$r \in B$，而$\mathsf{Q} \vdash \neg \sigma_r$，这不可能。若$T \vdash \neg \sigma_r$，则$\varphi_r(r) = 0$，所以$r \in A$，而$\mathsf{Q} \vdash \sigma_r$。因此$T$两个都不判定，且$\sigma_r$在$\mathfrak{N}$中为假，因为$r \notin A$。@fig:ginc-rosser在一个玩具理论中运行这场竞赛。

::: figure fig:ginc-rosser {fig=f5-ginc-rosser width=1.0}
@alg:ginc-rosser在玩具理论中的竞赛是这样进行的：“$\varphi_e(e) = 0$”的证明对应输出$0$的停机运行，反驳对应输出另一值的停机运行。对于$e = 0$，证明在第$0$阶段获胜；对于$e = 2$，反驳在第$1$阶段获胜；对于$e = 22$，其程序永不停止，所以在$50$个阶段内什么也没有出现。
:::

`examples/F5/arith`的函数`Race`是算法的循环。证明检查以函数的形式传入。

```go file=examples/F5/arith/search.go region=race
for s := 0; s < limit; s++ {
    if proof(s) {
        return 1, s
    }
    if refute(s) {
        return 0, s
    }
}
return -1, limit
```

## 算术的真理

::: proposition prop:ginc-th-n-not-ce (真理不是可枚举的吗？) {lean="none: the proof needs the representability theorem, which this library has not stated yet"}
理论$\operatorname{Th}(\mathfrak{N})$不是可枚举的。每个一致且公理集可枚举的理论$T \supseteq \mathsf{Q}$，都会留下某个真句子$\neg \kappa(\bar{e})$未被证明；它是$\Sigma_1$句子的否定。
:::

::: proof
$\operatorname{Th}(\mathfrak{N})$是完备的、一致的，并且包含$\mathsf{Q}$。如果它是可枚举的，那么借助@prop:cenum-complete-decidable就可以判定它，这与@thm:ginc-undecidable的第1部分矛盾。对第二个结论，$T$用@thm:ginc-sigma-one-complete证明了$\kappa(\bar{e})$对$e \in K$成立，所以那时它并没有证明$\neg \kappa(\bar{e})$。因此，$\{ e : T \vdash \neg \kappa(\bar{e}) \}$是$\overline{K}$的一个可枚举子集，而$\overline{K}$不是可枚举的（@prop:cenum-k-ce）。
:::

所以真不是可枚举的。塔斯基定理（@thm:inc-tarski）说得更多：真甚至不可定义。这个命题也回答了F2的@exr:inc-th-not-listable。

::: check chk:ginc-halting
1. @thm:ginc-undecidable的第2部分放弃了@thm:inc-first中的哪一个假设？
2. 在@alg:ginc-rosser中，$\sigma_e$和$\neg \sigma_e$能同时出现吗？
3. $\neg \kappa(\bar{e})$在$e = 22$成立时是否为真？
:::
