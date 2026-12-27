---
title: 本章小结
---

- 一个复数是可构造的，如果它的点能从0和1出发，用直尺和圆规作出（@def:rcc-constructible-number）。这恰好发生在它的实部和虚部都是可构造的时候（@prop:rcc-coordinates）。
- 可构造数构成$\mathbb{C}$的一个子域，它在开平方和取复共轭下封闭（@prop:rcc-field）。
- 一条直线与一条直线相交，可归结为一个一次方程；一条直线与一个圆相交，可归结为一个二次方程；两个圆相交，则沿它们的公共弦。因此每一步最多添入一个平方根，新作出的点位于$F(\sqrt d)$上，其中$d \in F$（@prop:rcc-new-point-degree）。
- 一个数是可构造的，当且仅当它位于一个二次扩张塔的顶端$\mathbb{Q} = K_0 \subset K_1 \subset \dots \subset K_n$（@thm:rcc-tower）。由塔律，它关于$\mathbb{Q}$的次数是2的幂（@thm:rcc-wantzel）。
- 不可约三次多项式的根次数为3，是不可构造的（@thm:rcc-cube）。所以$\sqrt[3]{2}$不可构造，没有作图能把立方体体积加倍。
- 由$\cos 3\theta = 4\cos^3\theta - 3\cos\theta$，数$2\cos 20^\circ$是不可约三次多项式$x^3 - 3x - 1$的根（@prop:rcc-cos20）。所以没有任何尺规作图能三等分$60^\circ$的角（@thm:rcc-trisection）。有刻度的直尺可以做到，因为滑动直尺相当于解一个三次方程。
- 林德曼证明了$\pi$是超越数，所以$\sqrt\pi$不可构造，没有作图能把圆化为正方形（@prop:rcc-squaring）。可构造数是可数的。
- $2\cos 72^\circ = \frac{\sqrt 5 - 1}{2}$给出了五边形（@prop:rcc-pentagon）。$2\cos\frac{2\pi}{7}$是不可约三次多项式$x^3 + x^2 - 2x - 1$的根，所以七边形不可构造（@prop:rcc-heptagon）。
- 阶为$p^a$的本原单位根，次数为$p^{a-1}(p - 1)$（@lem:rcc-prime-power）。所以正$n$边形需要$n = 2^k p_1 \cdots p_r$，其中$p_i = 2^{2^{m_i}} + 1$是互不相同的费马素数（@thm:rcc-polygon-necessary）。已知的费马素数是3、5、17、257和65537。该条件是说$\varphi(n)$是2的幂，并且不超过100的$n$中有24个满足这个条件。
- 次数是2的幂还不够。多项式$x^4 - x - 1$的根次数为4，是不可构造的（@ex:rcc-quartic），只有第六章的伽罗瓦群才能说明这一点。
