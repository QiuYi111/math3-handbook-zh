---
title: 本章小结
---

- 一个复形具有$d^2 = 0$，其微分提升次数。链复形通过$C^i = C_{-i}$来读取。上同调是$H^i = Z^i/B^i$（@def:chcx-cohomology），每个次数中的核与复形的精确性被取到（@prop:chcx-abelian）。
- 在任何阿贝尔范畴中，一个态射是满射当且仅当所有指向其目标对象的态射在覆盖后均可提升（@prop:chcx-covers）。借助这一规则，通过元素的追迹可证明五项引理、蛇引理和三乘三引理（@thm:chcx-five，@thm:chcx-snake，@lem:chcx-three-by-three）。
- 同伦是具有$s$的族，满足$f - g = ds + sd$（@def:chcx-homotopy）。同伦的态射在上同调上一致，且每一个加法函子保持同伦（@prop:chcx-additive-homotopy）。
- quasi-isomorphism 是同调上的同构。精确函子保持这一性质。复合 $\mathbb{Z}/4$ 中所有映射为 $2$ 是循环的且不合同（@prop:chcx-not-contractible）。
- 这次移动有$C[1]^i = C^{i+1}$和$d_{C[1]} = -d_C$。截断$\tau^{\le n}$和$\tau^{\ge n}$使上同调保留在$n$的一侧（@prop:chcx-truncation）。
- 同调代数中，Hom复形的上同调是同伦类群 $A \to B[n]$ (@thm:chcx-hom-cohomology)。张量积与Hom复形互为伴随，且A6的形式带有符号 (@thm:chcx-adjunction)。
- 一个双复形在某一列左侧和某一行下方满足 $0$，且具有精确的行，则其总复形是上同调平凡的（@thm:chcx-acyclic-rows）。因此，若一个态射在各行上是准同构，则它在总复形上也是准同构（@cor:chcx-rows-qis）。
- @sec:chcx-signs表格中有书的标记。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $\mathsf{Ch}(\mathcal{A})$ | 蕴含在阿贝尔范畴中的复流形的范畴 | @sec:chcx-complexes |
| $\mathsf{K}(\mathcal{A})$ | Abelian范畴中复形的同伦范畴 | @sec:chcx-homotopy |
| $Z^i(C)$, $B^i(C)$, $H^i(C)$ | 上循环，上边界，上同调 | @sec:chcx-complexes |
| $C[n]$ | $n$的平移 | @sec:chcx-shift |
| $\tau^{\le n}C$, $\tau^{\ge n}C$ | 在 $n$处的截断 | @sec:chcx-shift |
| $\sigma^{\le n}C$, $\sigma^{\ge n}C$ | 残酷的截断 | @sec:chcx-shift |
| $\operatorname{Hom}^\bullet(A, B)$ | 同调复形 | @sec:chcx-hom-tensor |
| $\operatorname{Tot}(C)$, $\operatorname{Tot}^{\oplus}(C)$, $\operatorname{Tot}^{\Pi}(C)$ | 总复形，带和运算与积运算 | @sec:chcx-double |
