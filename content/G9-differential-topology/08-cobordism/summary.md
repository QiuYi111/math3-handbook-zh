---
title: 本章小结
---

- 两个闭$n$维流形若合起来是某个紧流形（@def:cobd-cobordism）的边界，则它们配边。这些类构成群$\mathfrak{N}_n$，其中$2x = 0$；带定向时是$\Omega_n$。在乘积下它们构成分次环（@thm:cobd-group）。连通和的类等于两类的和（@eq:cobd-sum）。
- $\mathfrak{N}_0 = \mathbb{Z}/2$，$\mathfrak{N}_1 = 0$，$\mathfrak{N}_2 = \mathbb{Z}/2$，生成元为$[\mathbb{R}P^2]$；还有$\Omega_0 = \mathbb{Z}$和$\Omega_1 = \Omega_2 = 0$（@prop:cobd-low）。
- 两个流形配边，当且仅当从其中一个经有限次手术可得到另一个（@thm:cobd-surgery）。在维数$m \geq 4$中，每个定向类都包含一个单连通流形（@prop:cobd-simply-connected）。
- 映射$M \to S^k$的同伦类就是余维$k$的带框架子流形的带框架配边类（@thm:cobd-pontryagin）。映射的类等于正则值原像连同其框架。由一个带框架子流形构造的映射把管子的外部压成一点。
- $f \colon S^{2n-1} \to S^n$的霍普夫不变量是两条纤维的环绕数（@prop:cobd-hopf-linking）。
- $\pi_3(S^2) = \mathbb{Z}$，由环绕数$\operatorname{lk}(K, K^+)$给出；霍普夫映射是一个生成元。$\pi_{n+1}(S^n) = \mathbb{Z}/2$，对$n \geq 3$，由框架的转数给出（@thm:cobd-hopf-classes）。
- 对$k \geq n + 2$和$N \geq n + k + 1$，从$S^{n+k}$到$\mathbb{R}^N$中$k$维平面的 Thom 空间的映射同伦类是$\mathfrak{N}_n$（@thm:cobd-thom）。
- 陈述：$\mathfrak{N}_*$是$\mathbb{F}_2$上的多项式环，每个不是$2^j - 1$形式的次数都有一个生成元。$\Omega_* \otimes \mathbb{Q}$是以$[\mathbb{C}P^{2k}]$为生成元的多项式环（@thm:cobd-ring）。
- 若$M$是边界，则$\chi(M)$为偶数（@prop:cobd-euler）。若$M$是定向边界，则$\sigma(M) = 0$，因为能延拓到$W$上的类构成维数为一半的迷向子空间（@lem:cobd-half）。符号差可加且可乘（@thm:cobd-signature）。
- 陈述：施蒂费尔-惠特尼数决定$\mathfrak{N}_n$中的类；连同庞特里亚金数，它们决定$\Omega_n$中的类（@thm:cobd-numbers）。
- 整数形式的符号差由带有理主元的精确消元法得到（@alg:cobd-signature）。群的大小由数单项式得到（@alg:cobd-ranks）。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $\mathfrak{N}_n$ | 闭$n$维流形在配边下的群 | @sec:cobd-groups |
| $\Omega_n$ | 闭定向$n$维流形在定向配边下的群 | @sec:cobd-groups |
| $\mathfrak{N}_*$ | 无定向的配边环 | @sec:cobd-groups |
| $\Omega_*$ | 定向配边环 | @sec:cobd-groups |
| $H(f)$ | 映射$f \colon S^{2n-1} \to S^n$的霍普夫不变量 | @sec:cobd-framed |
| $\pi_n(X)$ | 映射$S^n \to X$的同伦类，这里$X$是球面 | @sec:cobd-framed |
| $\delta(K, v)$ | 带框架链环$K$及其框架$v$在$\mathbb{Z}/2$中的值 | @sec:cobd-framed |
| $\mathrm{Th}(E)$ | 向量丛$E$的 Thom 空间 | @sec:cobd-thom |
| $T_{k,N}$ | $\mathbb{R}^N$中$k$维平面的 Thom 空间 | @sec:cobd-thom |
| $c_M$ | 由子流形$M$得到的到 Thom 空间的映射 | @sec:cobd-thom |
| $Q_M$ | 闭定向流形$M$中间上同调上的形式 | @sec:cobd-numbers |
| $\sigma(M)$ | 闭定向流形$M$的符号差 | @sec:cobd-numbers |
