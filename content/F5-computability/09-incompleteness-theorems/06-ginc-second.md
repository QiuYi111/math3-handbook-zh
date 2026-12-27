---
title: 第二不完全性定理与洛布定理
---

F2 的第二不完全性定理（@thm:inc-second）说：公理可判定的理论$T \supseteq \mathsf{PA}$如果一致，就证明不了$\mathrm{Con}_T$。它的证明用了可推导性条件（F2 在@prop:inc-derivability-conditions中陈述了这些条件），也用了小金（@cor:inc-rosser）证明的罗瑟定理（@sec:ginc-halting）。本节说明这些条件从何而来，并推导出洛布定理；第二不完全性定理正是它的一个特例。

设$T$为这样的理论。关系“$x$编码了从$T$推出句子$y$的证明”是可判定的，且设$\mathrm{Prf}_T(x, y)$为证明@thm:ginc-representability所构造的公式。用$\Box \varphi$表示$\mathrm{Prov}_T(\overline{\ulcorner \varphi \urcorner})$（@def:inc-provability-predicate）。因此$\mathrm{Con}_T$是$\neg \Box \bot$。

::: proposition prop:ginc-derivability (可推导性条件) {lean="none: Mathlib has no proof system for first order logic"}
对于所有句子 $\varphi$ 和 $\psi$：

- D1：如果$T \vdash \varphi$，那么$T \vdash \Box \varphi$；
- D2: $T \vdash \Box (\varphi \to \psi) \to (\Box \varphi \to \Box \psi)$;
- D3: $T \vdash \Box \varphi \to \Box \Box \varphi$.

这就是对$\mathrm{Prf}_T$的@prop:inc-derivability-conditions。可推导性条件 D1 对每个表示$\mathsf{Q}$中关系的公式都成立。D2 和 D3 对其他这类公式可能不成立，本章陈述这两个条件时附了文献。
:::

::: proof
对于D1，设$n$表示由$T$导出$\varphi$的推导。则$\mathsf{Q} \vdash \mathrm{Prf}_T(\bar{n}, \overline{\ulcorner \varphi \urcorner})$成立，因为$\mathrm{Prf}_T$表示该关系，而${\exists}\mathrm{I}$得出$\mathsf{Q} \vdash \Box \varphi$。D2和D3的证明见[@hilbertbernays1939; @smith2013]。
:::

D2 说的是：$T$知道假言推理：对$\varphi \to \psi$和$\varphi$的两个推导，可以合成对$\psi$的一个推导。证明它需要$\mathsf{PA}$来验证合成推导的编码被正确地计算。

D3 的依据是形式化的$\Sigma_1$完备性：对每个$\Sigma_1$句子$\sigma$，都有$\mathsf{PA} \vdash \sigma \to \Box \sigma$。它是把@thm:ginc-sigma-one-complete的证明搬到$\mathsf{PA}$内部、对有界公式做归纳得到的；只有$\mathsf{Q}$是不够的。@thm:ginc-representability中的公式$\psi$照原样写并不是$\Sigma_1$，因为$z \preceq w$在$\to$下面藏着一个无界量词$\exists v$。但是$\mathsf{PA} \vdash z \preceq w \leftrightarrow z < S(w)$。由此，再加上用$u < S(z)$来界定$\forall u$，$\mathsf{PA}$证明$\Box \varphi$等价于一个$\Sigma_1$句子$\sigma$。对$\sigma$的形式化完备性，再加上 D1 和 D2 把$\sigma$和$\Box \varphi$在$\Box$下相互转换，就得到 D3。@fig:ginc-derivability显示了每个条件起什么作用。

::: figure fig:ginc-derivability {fig=f5-ginc-derivability width=1.0}
可推导性条件。D1 把$T$的一个定理变成关于$T$的一个定理。D2 是$\Box$下的假言推理。D3 是在$T$内部证明的 D1：从$\Box \varphi$出发，其中$\mathsf{PA}$证明了它等价于一个$\Sigma_1$句子，$T$推出$\Box \Box \varphi$。
:::

## 洛布定理

亨金问过：有没有句子$H$满足$T \vdash H \leftrightarrow \Box H$，它说的是“我是可证明的”？对角引理给出这样的句子。洛布的回答是$T$能证明它们；而**洛布定理**说得更多[@lob1955]。

::: theorem thm:ginc-lob (洛布定理) {lean="none: Mathlib has no proof system for first order logic"}
设$T$是$\mathcal{L}_A$中包含$\mathsf{PA}$且公理可判定的一个理论，设$\varphi$是一个句子。若$T \vdash \Box \varphi \to \varphi$，则$T \vdash \varphi$。
:::

::: proof
对$\mathrm{Prov}_T(y) \to \varphi$应用对角线引理（@thm:inc-diagonal），可得一个满足$T \vdash L \leftrightarrow (\Box L \to \varphi)$的句子$L$。由$T \vdash L \to (\Box L \to \varphi)$，用一次D1、两次D2，可得
$$ T \vdash \Box L \to (\Box \Box L \to \Box \varphi) . $$
用D3，得$T \vdash \Box L \to \Box \varphi$。由假设，得$T \vdash \Box L \to \varphi$，所以按$L$的取法得$T \vdash L$。于是D1给出$T \vdash \Box L$，所以$T \vdash \varphi$。
:::

@fig:ginc-lob给出了证明步骤。取$\varphi = \bot$，洛布定理说：若$T \vdash \neg \Box \bot$，则$T \vdash \bot$。所以，一致的$T$不证明$\mathrm{Con}_T$，这就是第二定理。这个证明完全不用@thm:inc-first。

::: figure fig:ginc-lob {fig=f5-ginc-lob width=1.0}
洛布定理的证明。对角线引理给出$L$，意思是“若我能被证明，则$\varphi$”。可导性条件给出$\Box L \to \Box \varphi$，假设把它变成$\Box L \to \varphi$，也就是$L$。D1给出$\Box L$，再用分离规则得$\varphi$。
:::

洛布定理还说明了$T$对自身可靠性的看法。句子$\Box \varphi \to \varphi$说的是“若$T$证明$\varphi$，则$\varphi$”。由洛布定理，$T$只对$T$已经证明了的词$\varphi$证明它。所以，即使只针对一个不可证明的句子，$T$也不能证明自身的可靠性。

::: check chk:ginc-second
1. $\mathrm{Con}_T$是$\Sigma_1$句还是$\Pi_1$句？
2. $T$是否证明了亨金问题中的句子$H$？
3. 在D1、D2、D3中，洛布定理的证明多次用到哪一个？
:::
