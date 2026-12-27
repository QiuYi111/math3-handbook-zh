---
title: 链接：可表函子
---

F6 称一个函子是可表的，如果它就是映射到某个固定对象的集合。本节用这种语言重述第 9.7 节。后续章节不依赖它。

## 上同调作为映射到一个空间之中 {#sec:coh-link-representable link=F6}

设$\mathcal{H}$是对象为连通 CW 复形、态射为映射的同伦类的范畴。函子$H^1(\cdot; \mathbb{Z})$再复合忘却到集合的函子，是$\mathcal{H}$上的预层（@def:yon-presheaf）。由@thm:coh-circle-maps，双射$[X, S^1] \to H^1(X; \mathbb{Z})$和$[f] \mapsto f^* u$对$X$是自然的。因此这个预层是可表的，表示对象为圆（@def:yon-representable），万有元素为$u$（@def:yon-universal-element）。

由 Yoneda 引理（@thm:yon-lemma），从这个预层到自身的自然映射对应于$H^1(S^1; \mathbb{Z}) \cong \mathbb{Z}$的元素。所以每个这样的映射都是乘以一个整数$k$；在映射上，它是与圆上的映射$z \mapsto z^k$的复合。

每个度数都有同样的结论。对每个阿贝尔群$G$和每个$n \ge 1$，存在一个 CW 复形，满足$\pi_n \cong G$，其余同伦群都平凡；这就是$G$在度数$n$上的 Eilenberg-MacLane 空间。于是$H^n(X; G)$是从$X$到这个空间的映射的同伦类的集合，且对$X$是自然的。Brown 的可表示性定理 [@brown1962] 是反向的结论。设$F$是从带基点的连通 CW 复形的同伦范畴到带基点的集合的逆变函子。设$F$把任意楔和变为乘积。并设它具有如下 Mayer-Vietoris 性质。设$X = A \cup B$，其中$A$和$B$是子复形，使得$A$、$B$和$A \cap B$连通且含有基点。那么，$F(A)$和$F(B)$中在$A \cap B$上取值相同的任意两个元素，都是$F(X)$中某个元素的限制。则$F$是可表的。
