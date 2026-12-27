---
title: 本章小结
---

- 集合$S$上的滤子是满足以下条件的子集族：包含$S$，不含$\emptyset$，并在超集和有限交下封闭（@def:club-filter）。主滤子$\langle A \rangle$（@def:club-principal）是有限集上的全部滤子，因此$n$个点带有$2^n - 1$个滤子。余有限集构成弗雷歇滤子（@def:club-frechet）。理想是滤子的对偶（@def:club-ideal）。
- 超滤子包含每个集合或其补集（@def:club-ultrafilter）。它等同于极大滤子，也等同于这样的滤子：对它所包含的每个并，它包含其中一部分（@prop:club-ultrafilter-char）。超滤子是主滤子当且仅当它包含有限集（@prop:club-finite-principal）。
- 根据选择公理，由佐恩引理，每个滤子都可扩展为超滤子（@thm:club-ultrafilter-exists）。因此$\omega$上存在非主超滤子，而证明并未说出它们包含哪些集合。
- 沿$\omega$上的超滤子取极限，每个有界序列恰有一个极限（@ex:club-ultralimit）。非主超滤子给出配对拉姆齐定理的简短证明（@thm:club-ramsey），超滤子还可用来构造超积（第9.3节）。
- 在正则不可数基数$\kappa$中，俱乐部是闭无界集（@def:club-club）。少于$\kappa$个俱乐部之交仍含一个俱乐部，包含某个俱乐部的集合构成俱乐部滤子（@thm:club-club-filter）。正规函数的值域和不动点集都是俱乐部（@prop:club-fixed-points）。
- $\kappa$个俱乐部的对角交是俱乐部（@def:club-diagonal-intersection，@prop:club-diagonal）。平稳集与每个俱乐部相交（@def:club-stationary）。共尾度为$\omega$的序数在$\omega_2$中构成平稳集，但不是俱乐部（@prop:club-cof-omega-stationary）。
- 福多引理：平稳集上的回归函数在某个平稳子集上是常数（@def:club-regressive，@thm:club-fodor）。
- 乌拉姆定理：$\omega_1$上不存在对可数交封闭的非主超滤子，因此不存在取值$0$和$1$、定义在$\omega_1$的所有子集上的测度，使得它在每个点上取值为 0（@thm:club-ulam）。证明用了乌拉姆矩阵。
- Mathlib 中有`Filter`、`Ultrafilter`、`Filter.cofinite`、`Filter.hyperfilter`、`IsClub`和`IsStationary`，福多引理是`exists_isStationary_preimage_singleton`。
