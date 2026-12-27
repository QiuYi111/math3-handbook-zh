---
title: 本章小结
---

- 一个保持定向的圆同胚有一个提升$F$，该提升递增且满足$F(x + 1) = F(x) + 1$，在整数意义下唯一（@def:rotn-circle-homeomorphism，@lem:rotn-lift，@fig:rotn-lift）。阿诺德族$F_{\omega, K}(x) = x + \omega + \frac{K}{2\pi} \sin 2\pi x$包含对$0 \le K \le 1$的同胚和对$K < 1$的微分同胚（@def:rotn-arnold-family，@eq:rotn-arnold）。N4周期方程的普鲁弗角给出一个圆同胚，用于计数解的零点。
- 旋转数$\rho(F) = \lim (F^n(x) - x)/n$存在，不依赖于$x$，并且对所有的$n$有$|F^n(x) - x - n\rho(F)| < 1$（@lem:rotn-displacement、@thm:rotn-rotation-number、@eq:rotn-error、@def:rotn-rotation-number、@fig:rotn-subadditive）。所以，$(F^n(x) - x)/n$以小于$1/n$的误差算出它（@alg:rotn-number）。旋转数在共轭下不变，并且它关于映射是单调且连续的（@prop:rotn-conjugacy、@prop:rotn-continuity）。
- 旋转数为有理数当且仅当存在周期点。若它以最简形式表示为$p/q$，则每个周期点的本征周期为$q$，并满足$F^q(x) = x + p$（@thm:rotn-rational）。每个轨道在圆上按旋转角度$\rho$的轨道有序排列（@prop:rotn-order，@eq:rotn-order，@fig:rotn-order）。对于任意有理数$\rho$，每个轨道最终趋于一个周期轨道（@prop:rotn-rational-limit，@fig:rotn-periodic）。
- 对无理数$\rho$，存在单调的半共轭$h$，满足$h \circ f = R_\rho \circ h$；当某个轨道稠密时，它就是共轭（@thm:rotn-poincare）。否则，$f$有游荡区间，并且每个轨道都聚在同一个康托集上（@def:rotn-wandering-interval、@exr:rotn-poincare-limit）。邓乔伊的例子把旋转的一个轨道吹胀成一列弧（@prop:rotn-denjoy-example、@fig:rotn-denjoy、@fig:rotn-semiconjugacy）。
- 邓乔伊定理：若$\log f'$有有界变差，特别地，若$f$是$C^2$，并且$\rho$是无理数，则$f$没有游荡区间，且与$R_\rho$共轭（@thm:rotn-denjoy）。证明估计了$f^q$在以下弧上的扭曲：这些弧直到最近的返回时间$q$仍互不相交（@lem:rotn-disjoint-arcs、@eq:rotn-distortion、@eq:rotn-denjoy-product）。
- 在阿诺德族中，$\omega \mapsto \rho(F_{\omega, K})$对$0 < K \le 1$是魔鬼阶梯：对唯一的$\omega$，它取每个无理数值；对每个有理数$p/q$，它取有理数值；这些取值在一个闭区间上，该区间由@eq:rotn-locked给出（@thm:rotn-staircase）。这些台阶构成$(\omega, K)$平面中的阿诺德舌，可用二分法算出（@def:rotn-tongue、@alg:rotn-tongue、@fig:rotn-tongues）。当$K = 1$时，这些台阶填满一个长度全集的集合。
- 在环面上，线性流的返回映射是旋转（@fig:rotn-torus-flow）。无理旋转的最近返回时间是连分数$q_k$的收敛项的分母（$\rho$）（@prop:rotn-closest-returns）。点$j\rho \bmod 1$、$0 \le j < N$将圆分割成至多三个长度的弧段（@prop:rotn-three-distance、@fig:rotn-three-distance）。
