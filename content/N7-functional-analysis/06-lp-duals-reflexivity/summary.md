---
title: 本章小结
---

- 设$1 < p < \infty$。对每个$f \ne 0$∈$L^p$，都有归一化函数$u_f \in L^q$，满足$\lVert u_f \rVert_q = 1$和$\int f u_f = \lVert f \rVert_p$（@def:refl-norming）。泛函$\varphi_g(f) = \int f g$的范数为$\lVert g \rVert_q$，恰在$u_g$处取到（@prop:refl-holder-norm）。@alg:refl-norming计算了阶梯函数$u_f$。
- 对$1 < p < \infty$及每一个测度，映射$g \mapsto \varphi_g$是$L^q$到$(L^p)^*$的等距同构（@thm:refl-lp-dual）。证明先对有限测度应用拉东-尼科迪姆定理，再推广到$\sigma$-有限测度及任意测度。泛函的密度可由$F(x) = \varphi(\mathbf{1}_{[0, x]})$求得（@ex:refl-volterra-density）。
- 对$\sigma$-有限测度，$L^1$的对偶是$L^\infty$（@thm:refl-l1-dual）；没有$\sigma$-有限性时，此结论可能不成立（@ex:refl-infinite-atom）。$L^\infty[0, 1]$的对偶比$L^1[0, 1]$大：在$0$附近对平均值取巴拿赫极限，得到的泛函不能由任何$h \in L^1$给出（@prop:refl-linfty-dual）。$L^\infty(\mu)$的对偶是$\operatorname{ba}(\mu)$，即有界可加集函数（@thm:refl-ba）。
- 若一个赋范空间的自然嵌入$J$映满$X^{**}$（@def:refl-reflexive），则称它为自反空间。$L^p$和$\ell^p$在$1 < p < \infty$时是自反的（@prop:refl-ellp）。$c_0$的二重对偶是$\ell^\infty$（@prop:refl-c0-bidual）。可分的自反空间其对偶也可分（@lem:refl-separable），因此$c_0$、$\ell^1$、$L^1[0, 1]$和$C[0, 1]$都不是自反的（@thm:refl-not-reflexive）。詹姆斯空间与其二重对偶等距，但仍不是自反的。
- 赫尔利引理指出：对有限多个泛函，可以找到$X$中的向量，使它与某个$X^{**}$中的向量在这些泛函上取值相同，且范数几乎相同（@lem:refl-helly）。凸性模$\delta_X(\varepsilon)$衡量单位球的“圆”的程度（@def:refl-modulus），而@alg:refl-modulus计算了平面中$\ell^p$的凸性模。每个一致凸的巴拿赫空间都是自反的（@thm:refl-milman-pettis）。
- 自反空间的闭子空间、与其同构的空间以及商空间都是自反的（@thm:refl-subspace，@prop:refl-isomorphic，@cor:refl-quotient）。导函数属于$L^p$的绝对连续函数构成的空间$W^{1,p}$，在$1 < p < \infty$时自反，在$p = 1$时不自反（@ex:refl-sobolev）。巴拿赫空间自反当且仅当其对偶自反（@thm:refl-dual-reflexive），所以$\ell^\infty$和$L^\infty[0, 1]$都不自反。
- 在自反空间中，每个有界线性泛函都在闭单位球上取到其范数（@prop:refl-attain），詹姆斯证明了逆命题。在$C[0, 1]$上，泛函$\int_0^{1/2} f - \int_{1/2}^1 f$取不到其范数。$x_0$到$\ker \varphi$的距离为$|\varphi(x_0)| / \lVert \varphi \rVert$，只有当$\varphi$取到其范数时，这个距离才能取到（@prop:refl-no-nearest）。@alg:refl-attain计算了$C[0, 1]$上的近似最大值点。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $u_f$ | $f$在$L^p$中的归一化函数，即函数$\lvert f \rvert^{p - 1} \operatorname{sgn} f$除以$f$的范数的$p - 1$次方 | @sec:refl-examples |
| $\varphi_g$ | $L^p$上的泛函$f \mapsto \int f g$，由$L^q$中的函数$g$确定 | @sec:refl-examples |
| $W^{1,p}$ | $[0, 1]$上满足$f'$∈$L^p$的绝对连续函数$f$构成的空间，范数为$f$的范数加上$f'$在$L^p$中的范数 | @sec:refl-properties |
| $\operatorname{ba}(\mu)$ | 在一个测度$\mu$的零测集上取零的有界可加集函数构成的空间，配有全变差范数 | @sec:refl-l1-dual |
| $\delta_X(\varepsilon)$ | 赋范空间$X$的凸性模 | @sec:refl-milman-pettis |
