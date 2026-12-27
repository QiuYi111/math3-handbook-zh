---
title: 练习
---

::: exercise exr:idty-j-type {level=1}
写出常数 J 的类型，对应 @def:idty-j在 $A = \mathbb{N}$ 中的情形，以及动机 $C\,x\,y\,p = \mathrm{Id}_{\mathbb{N}}(y, x)$。基例 $c$ 必须是哪种项的项？
:::

::: exercise exr:idty-sym {level=1}
再次用路径归纳法证明对称性，这次使用 J 的带基点形式和基点$x$。给出动机和基例，并验证这个定义也满足$\mathrm{sym}(\mathrm{refl}_x) \equiv \mathrm{refl}_x$。
:::

::: exercise exr:idty-transport-refl {level=1}
证明对每个族 $P$ 和每个 $u : P\,a$ 都有 $\mathrm{transport}^P(\mathrm{refl}_a, u) \equiv u$。这一步使用了第11.2节中的哪条规则？
:::

::: exercise exr:idty-ap-refl {level=1}
用路径归纳法证明：对每条路径$p : \mathrm{Id}_A(x, y)$，都有$\mathrm{ap}_{\mathrm{id}}(p) = p$。当$p$是变量时，这个等式按$\equiv$成立吗？
:::

::: exercise exr:idty-assoc {level=2}
依其第一条路径进行归纳定义$\mathrm{trans}$，使得得到$\mathrm{trans}(\mathrm{refl}_x, q) \equiv q$，并证明该定义的结合律。
:::

::: exercise exr:idty-ap-trans {level=2}
通过对 $p$ 而不是 $q$ 作归纳，证明 $\mathrm{ap}_f(\mathrm{trans}(p, q)) = \mathrm{trans}(\mathrm{ap}_f(p), \mathrm{ap}_f(q))$，其中 $\mathrm{trans}$ 如 @prop:idty-trans 所述。基例中出了什么问题？如何修正？
:::

::: exercise exr:idty-k-uip {level=2}
证明：对 $A$ 的公理 K，蕴含对每个圈 $p : \mathrm{Id}_A(x, x)$ 都有 $\mathrm{Id}(p, \mathrm{refl}_x)$ 成立。然后不用 K，从这一事实推出 $A$ 的 UIP（同一性证明的唯一性）。
:::

::: exercise exr:idty-contr-prop {level=2}
证明可缩类型是一个命题：从$\mathrm{isContr}(A)$构造$\mathrm{isProp}(A)$的一个项。
:::

::: exercise exr:idty-groupoid-left {level=3}
设 $\mathrm{trans}'$ 为 @exr:idty-assoc 的传递性，通过对第一条路径作归纳来定义。证明 $\mathrm{trans}'$ 关于 @thm:idty-groupoid 的所有定律。现在哪条定律按$\equiv$成立？然后证明对所有 $p$ 和 $q$ 都有 $\mathrm{trans}(p, q) = \mathrm{trans}'(p, q)$。
:::

::: exercise exr:idty-loops {level=3}
证明@thm:idty-k-uip的逐点形式：对 $x : A$，公理 K 对所有族在 $x$ 处成立，当且仅当$x$处的每个圈都等于 $\mathrm{refl}_x$。同时证明，若这在每一点都成立，则推出 $A$ 的 UIP。
:::

::: exercise exr:idty-bool-equivs-tt {level=3}
在类型论中证明@prop:idty-bool-equivs，其中 $\mathrm{Bool} \simeq \mathrm{Bool}$ 如 @def:idty-equivalence，并使用函数扩展性。说明你在哪里用到了 $\mathrm{biinv}(f)$ 是命题这一点。
:::

::: exercise exr:idty-not-lean-general {level=3 lean=true}
推广 @thm:idty-not-lean：设 `α : Type` 与 `e ≠ Equiv.refl α` 之间有等价 `e : α ≃ α`，并设 `ua` 对每个 `e` 都满足 `Equiv.cast (ua e) = e`。证明 `False`，既在纸上证明，也在 Lean 中证明。
:::

::: lean exr:idty-not-lean-general
:::

::: exercise exr:idty-groupoid-interpretation {level=4}
阅读[@hofmann1998]。对解释为群胚 $G$ 的闭类型，写出 $\mathrm{Id}$、$\mathrm{refl}$ 和 J 的解释，并验证 J 的计算规则。然后证明宇宙不满足 UIP。
:::

::: exercise exr:idty-hott-paths {level=4}
设 $p : \mathrm{Id}_A(a, b)$ 和 $c : A$，并设 $q$ 为 $\mathrm{Id}_A(c, a)$、$\mathrm{Id}_A(a, c)$、$\mathrm{Id}_A(a, a)$ 三种情形下的一条路径。证明三条路径 $\mathrm{transport}^{\lambda x.\,\mathrm{Id}(c, x)}(p, q) = \mathrm{trans}(q, p)$、$\mathrm{transport}^{\lambda x.\,\mathrm{Id}(x, c)}(p, q) = \mathrm{trans}(\mathrm{sym}(p), q)$ 和 $\mathrm{transport}^{\lambda x.\,\mathrm{Id}(x, x)}(p, q) = \mathrm{trans}(\mathrm{sym}(p), \mathrm{trans}(q, p))$。与[@hottbook2013]第2.11节比较。
:::

::: exercise exr:idty-compute-laws {level=2 compute=true}
运行 `idty -laws`，并解释为什么 `trans_refl` 的迹以 `δ trans` 开头，而其他的迹以两个 β 步开头。然后作为定理验证 `sym` 的计算规则：用 `idty -check` 和 `-type` 检查项 `λ(α : Type). λ(x : α). Id.refl (Id α x x) (Id.refl α x)` 与类型 `Π(α : Type). Π(x : α). Id (Id α x x) (sym α x x (Id.refl α x)) (Id.refl α x)` 是否对得上，并读懂迹。
:::

::: exercise exr:idty-compute-whnf {level=2 compute=true}
用 `idty -whnf` 计算 `transport Nat (λ(n : Nat). Id Nat n n) 2 2 (Id.refl Nat 2) (Id.refl Nat 2)`、`trans Nat 1 1 1 (Id.refl Nat 1) (Id.refl Nat 1)` 和 `ap Nat Bool (λ(n : Nat). Bool.true) 3 3 (Id.refl Nat 3)`。数出每一步的步数，并说明为什么最后一个结果仍含有一个 β-可约项。
:::

::: exercise exr:idty-lean-transport {level=2 lean=true}
在 Lean 中，用`Eq.rec`和动机`fun x _ => P x`定义`transport P h u`。用`rfl`证明`transport P rfl u = u`，证明@prop:idty-transport的第二条定律，并说明`transport P h u = h ▸ u`按`rfl`成立。
:::

::: lean exr:idty-lean-transport
:::

::: exercise exr:idty-lean-bool {level=2 lean=true}
在 Lean 中，用`Equiv.ext`和第11.7节的定理`bool_equivs`证明每个`e : Bool ≃ Bool`都满足`e.trans e = Equiv.refl Bool`。这说明@fig:idty-bool中的两个圈有什么性质？
:::

::: lean exr:idty-lean-bool
:::
