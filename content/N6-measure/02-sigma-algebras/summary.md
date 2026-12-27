---
title: 本章小结
---

- 一个集合代数包含$X$及其成员的补集和两个成员的并集；一个σ-代数也包含可数并集（@def:salg-algebra、@def:salg-sigma-algebra）。幂集、划分单元的并集以及可数集和余可数集都是σ-代数（@ex:salg-examples）。区间有限并集$(a, b]$构成一个代数，但不是σ-代数（@prop:salg-intervals-algebra）。
- 由一族生成的σ-代数$\sigma(\mathcal{C})$是包含该族的所有σ-代数的交集（@def:salg-generated）。对于有限族，它由它的$k$个原子的$2^k$个并组成（@prop:salg-atoms、@alg:salg-generate）。
- 开集生成伯雷尔集 $\mathcal{B}(X)$（@def:salg-borel）。在 $\mathbb{R}$ 上，开区间生成它们，半开区间 $(a, b]$、半直线 $(-\infty, x]$ 以及闭集（@prop:salg-borel-generators）也生成它们。在 $\mathbb{R}^n$ 上，二进制矩形生成它们（@prop:salg-dyadic）。
- 测度是可数可加函数 $\mu : \mathcal{A} \to [0, \infty]$，满足 $\mu(\emptyset) = 0$（@def:salg-measure）。例如计数测度、狄拉克测度 $\delta_a$ 以及点质量的和（@ex:salg-measure-examples）。
- 测度是单调的，也是可数次可加的（@prop:salg-subadditive）。测度在递增序列上连续；如果某个集合的测度有限，它也在递减序列上连续（@thm:salg-continuity）；集合 $\{n, n + 1, \dots\}$ 说明这个条件是必需的。
- 当零集的子集都可测时，测度是完备的（@def:salg-null-set，@def:salg-complete）。每个测度都有一个完备化，它是最小的完备测度，并且扩展了原来的测度（@thm:salg-completion）。
- π 系包含其任意两个成员的交集；Dynkin 系包含补集和可数不交并（@def:salg-pi-system，@def:salg-dynkin）。包含 π 系的 Dynkin 系，也包含该 π 系生成的 σ-代数（@thm:salg-pi-lambda，@alg:salg-classify）。
- 两个总质量相同的有限测度，若在 π 系上一致，则在它生成的 σ-代数上也一致（@thm:salg-uniqueness）；σ-有限测度也有同样的结论（@prop:salg-sigma-finite-uniqueness）。在 $\mathbb{R}$ 上的 Borel 测度若在有界区间上有限，则它在 Borel 集上的值由它在区间 $(a, b]$ 上的值决定（@cor:salg-line）。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $\mu(.)$ | 测度下集合的测度 | @sec:salg-measures |
| $\sigma(.)$ | 由一组集合生成的σ-代数 | @sec:salg-generated |
| $\mathcal{B}(.)$ | 拓扑空间的 Borel 集构成的 σ-代数 | @sec:salg-generated |
| $\delta_{.}$ | 点处的 Dirac 测度 | @sec:salg-measures |
