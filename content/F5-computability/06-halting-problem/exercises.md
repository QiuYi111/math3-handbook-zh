---
title: 练习
---

::: exercise exr:halt-index-short {level=1}
找出程序$\mathrm{dec}(1, 3), \mathrm{inc}(0)$的编号及其计算的一个自变量函数。然后找出程序$P_{100}$及其函数。
:::

::: exercise exr:halt-first-partial {level=1}
使用@fig:halt-numbering证明$\varphi_e$对每一个$e < 20$都是全定义的。哪一个是最小的$e$满足$W_e \ne \mathbb{N}$？
:::

::: exercise exr:halt-universal-loop {level=2}
遵循@alg:halt-universal对$P_{22} = \mathrm{dec}(0, 1)$和输入$0$的解释。给出其轨迹的前三行$(\ell, c, G)$，并说明为何它永远不会停止。
:::

::: exercise exr:halt-zero-input {level=2}
证明$\{ e : \varphi_e(0) \downarrow \}$是不可判定的。利用s-m-n定理，从$e$构造一个程序，该程序忽略其输入，并在$e$上运行$P_e$。
:::

::: exercise exr:halt-total-set {level=2}
使用函数$g(a) = s^1_1(e, a)$的@sec:halt-smn来证明$\{ e : \varphi_e \text{ total} \}$是不可判定的。
:::

::: exercise exr:halt-k-range {level=2}
证明$K$是某个总可计算函数的值域。利用@alg:halt-dovetail以及$K$是无限的这一事实。
:::

::: exercise exr:halt-s-blank {level=3}
1. 若$S$是可计算的，则可以判定形式为@def:turm-busy-beaver的图灵机是否在空白带上停机。
2. 证明这个问题是不可判定的：从$e$出发，构造一台图灵机，当它在空白带上的运行恰好终止时，表示$P_e$在$e$上终止，使用@thm:turm-equivalence和@thm:halt-smn。
:::

::: exercise exr:halt-two-values {level=3}
若 $\psi(e) = 1$ 成立则令 $\varphi_e(e) = 0$；若 $\varphi_e(e)$ 有定义且不满足 $0$，则令 $\psi(e) = 0$；否则令 $\psi(e)$ 未定义。证明 $\psi$ 是部分可计算的，并且没有全可计算的扩展。因此，即使函数的值域属于 $\{ 0, 1 \}$，也可能不存在这样的扩展。
:::

::: exercise exr:halt-smn-length {level=3}
证明在固定$e$、$m$和$n$的情况下，$s^m_n(e, a)$在$a$中是单射的，并且$s^m_n(e, a) > e$。再次得出每一个可计算函数都有无穷多个索引。
:::

::: exercise exr:halt-turing1937 {level=4 source=turing1937}
第8节证明了，没有任何机器可以判定另一台机器是否是「无环」的，也就是说，它是否会打印出无限多个数字。阅读该论证。解释为何使用无环机器而非停机机器，以及该节中的对角线机器如何对应于@thm:halt-halting中的$D$。
:::

::: exercise exr:halt-rado1962 {level=4 source=rado1962}
兰兰的文章证明$\Sigma$是不可计算的。给出一个较弱事实的简短证明：假设$\Sigma$是可计算的，构造一台具有$C$个状态的机器，该机器计算$x \mapsto \Sigma(2x) + 1$，在它前面放置$\mathrm{Wr}_x$个@thm:halt-busy-beaver，并合理选择$x$。
:::

::: exercise exr:halt-compute {level=2 compute=true}
使用 Go 包 `examples/F5/univ`，结合 `go test ./F5/univ` 来自 `examples`，或编写自己的程序。

1. 对第一章的多倍数数量运行`Universal`，针对$x, y \le 3$，并将输出结果与轮次数量与直接运行的步骤进行比较。
2. 运行 `Dovetail` 在 $P_{56}$ 上，共进行 $20$ 个阶段。哪些输入被列出，以及在哪些阶段？
3. 用 `Smn` 构造 $s^1_1(e_{\mathrm{Mult}}, 3)$，并验证它对 $y \le 10$ 计算出 $3y$。
:::

::: exercise exr:halt-lean {level=2 lean=true}
在 Lean 中使用 Mathlib，由`ComputablePred.halting_problem`证明`¬ComputablePred fun c => (Nat.Partrec.Code.eval c 0).Dom`。然后阅读`ComputablePred.halting_problem_re`和`Nat.Partrec.Code.eval_part`的陈述，说明它们分别对应本章的哪些结论。
:::

::: lean exr:halt-lean
:::
