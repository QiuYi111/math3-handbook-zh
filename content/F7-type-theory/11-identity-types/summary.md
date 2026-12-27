---
title: 本章小结
---

- 相等有两种形式：定义相等，由内核判定；以及恒等类型，它的项是证明（@fig:idty-opening）。在 Lean 中，`Eq`是`Prop`中的恒等类型，而重写是一种消去。
- 恒等类型有形成规则、$\mathrm{refl}$，以及带计算规则的消去子 J（@def:idty-identity、@def:idty-j、@fig:idty-j）。Lean 的`Eq.rec`是有基点情形下的 J。第 9 章的内核接受`Id`和 J（@alg:idty-j）。
- 路径归纳给出对称性、传递性、函数的作用和运输（@prop:idty-symm，@prop:idty-trans，@prop:idty-ap，@def:idty-transport，@prop:idty-transport，@fig:idty-transport）。一个类型的路径构成群胚，这里的相等指路径相等（@thm:idty-groupoid，@fig:idty-groupoid），内核检查每条定律（@alg:idty-paths）。
- UIP 与公理 K 等价（@def:idty-uip，@thm:idty-k-uip），群胚模型表明二者都不能由规则推出（@thm:idty-hofmann-streicher，@fig:idty-groupoid-model）。在 Lean 中，二者都由证明无关性成立（@prop:idty-lean-uip）。
- 函数外延性也不能由规则推出。Lean 由商类型证明它，而 W 类型需要它。
- 把类型看作空间：可缩类型、命题和集合是最初的几个 h-层次（@def:idty-contractible，@fig:idty-hlevels）。等价是双可逆映射（@def:idty-equivalence），小的有限类型有$n!$个这样的映射（@alg:idty-equivs）。
- 单值性公理使$\mathrm{idtoeqv}$成为等价（@def:idty-univalence，@fig:idty-univalence），并推出函数外延性（@thm:idty-ua-funext）。它在单纯集合和立方集合中都有模型。
- `Bool ≃ Bool`有两个元素（@prop:idty-bool-equivs，@fig:idty-bool），所以单值性与 Lean 的证明无关性矛盾（@thm:idty-not-lean，@fig:idty-lean）。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $\mathrm{Id}_A(a, b)$ | 术语 $a$ 和 $b$ 在 $A$ 中的同构类型 | @sec:idty-rules |
| $\mathrm{refl}_a$ | $a$的自反路径 | @sec:idty-rules |
| $\mathrm{J}$ | 同构类型的消去算子，路径归纳 | @sec:idty-rules |
| $\mathrm{sym}(p)$ | 路径 $p$ 的逆 | @sec:idty-groupoid |
| $\mathrm{trans}(p, q)$ | 路径$p$与路径$q$的合成 | @sec:idty-groupoid |
| $\mathrm{ap}_f$ | 函数$f$对路径的作用 | @sec:idty-groupoid |
| $\mathrm{transport}^P(p, u)$ | 沿家族 $P$ 中路径 $p$ 运输 $u$ | @sec:idty-groupoid |
| $\mathrm{isContr}(A)$ | $A$ 可收缩的证明类型 | @sec:idty-homotopy |
| $\mathrm{isProp}(A)$ | $A$ 是一个命题的证明类型 | @sec:idty-homotopy |
| $\mathrm{isSet}(A)$ | $A$ 是一个集合的证明类型 | @sec:idty-homotopy |
| $\mathrm{biinv}(f)$ | $f$ 的左逆和右逆的类型及其路径 | @sec:idty-homotopy |
| $A \simeq B$ | 从$A$到$B$的等价类型 | @sec:idty-homotopy |
| $\mathrm{idtoeqv}$ | 从类型间路径到等价的关系映射 | @sec:idty-homotopy |
| $\mathrm{ua}$ | $\mathrm{idtoeqv}$的单值性所给出的逆 | @sec:idty-homotopy |
