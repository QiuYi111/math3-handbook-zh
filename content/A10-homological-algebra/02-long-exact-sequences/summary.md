---
title: 本章小结
---

- 复形的短正合序列给出长正合序列（@thm:lexh-long-exact）。连接态射提升余循环，作用$d$后再拉回，不带符号（@prop:lexh-delta-formula）。它是自然的（@prop:lexh-natural）。
- 对于无挠群的复形$C$，$H^i(C/nC)$由$H^i(C)/nH^i(C)$与$H^{i+1}(C)$的$n$-挠部分构成。Bockstein 同态满足$\beta^2 = 0$；对于素数$p$，它能看出$\mathbb{Z}/p$型的直和项（@prop:lexh-bockstein）。
- $f\colon A \to B$的锥的项是$A^{i+1} \oplus B^i$和$d(a, b) = (-da,\ fa + db)$。它零调当且仅当$f$是准同构（@cor:lexh-cone-qis）；它可缩当且仅当$f$是同伦等价（@thm:lexh-cone-contractible）。
- 对于短正合序列，$\operatorname{cone}(f) \to C$是准同构；若序列在每一维都分裂，它也是同伦等价（@prop:lexh-ses-cone，@thm:lexh-split-cone）。通过它，$\pi$变为$-\delta$（@prop:lexh-triangle-sign）。
- $\iota$的锥同伦等价于$A[1]$，下一个态射是$-f[1]$（@thm:lexh-rotation）。所以$[X, -]$和$[-, X]$给出长正合序列（@cor:lexh-hom-sequence）。
- 带满射的拉回方框给出 Mayer-Vietoris 序列（@prop:lexh-mayer-vietoris）。两个单射的复合给出由四条序列组成的辫（@prop:lexh-triple）。上同调保持模的滤过余极限（@prop:lexh-filtered）。
- @sec:lexh-signs表列出了本章的符号。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $\delta$ | 长正合序列的连接态射 | @sec:lexh-sequence |
| ${}_nM$ | 阿贝尔群的$n$-挠部分 | @sec:lexh-bockstein |
| $\beta$ | Bockstein 同态 | @sec:lexh-bockstein |
| $\operatorname{cone}(f)$ | 态射的锥，带有态射$\iota$和$\pi$ | @sec:lexh-cone |
| $\operatorname{cyl}(f)$ | 某态射的柱体 | @sec:lexh-ses-cone |
| $[X, Y]$ | 态射的同伦类构成的群 | @sec:lexh-rotation |
