---
title: 补充阅读
---

## 历史

黎曼于1859年提出了素数个数的公式，并附有证明草图，他还提出了高度为$T$[@riemann1859]的零点个数。H. von Mangoldt 于1895年证明了显式公式，其中包括$\psi(x)$[@vonmangoldt1895]的公式。1905年，他给出了关于$N(T)$的公式的证明，误差项为$O(\log T)$[@vonmangoldt1905]。使用 Jensen 公式的简短证明参照 R. Backlund [@backlund1918]。O. Perron 于1908年证明了他关于一般狄利克雷级数的公式[@perron1908]。

Ch.-J. de la Vallée Poussin 于1899年证明了带有$\sqrt{\log x}$的误差项[@vallee1899]。H. von Koch 于1901年说明了黎曼假设所给出的结果[@vonkoch1901]，L. Schoenfeld 于1976年找到了较好的常数[@schoenfeld1976]。J. E. Littlewood 于1914年证明了$\pi(x) - \operatorname{li}(x)$无限次改变符号[@littlewood1914]。

## 它去了哪里

第八章使用了带有异常零点的@thm:anxf-explicit-l。第十一章在没有假设的情况下证明，误差对模的平均是小的，其中模到接近$\sqrt x$为止。第十二章考虑短区间中的$x$，此时具有较大$\beta_\rho$的零点个数起决定作用。

@thm:anxf-smooth将素数幂的和与零点的和配对。这与泊松公式类似，后者将一个关于$\mathbb{Z}$的和与对偶群上的和配对。A. P. Guinand [@guinand1948] 和 A. Weil [@weil1952b] 将显式公式表述为此形式。N8 分册介绍了傅里叶分析的对偶性，T18 用其研究了$\zeta(s)$的零点之间的相关性。

## 其他书籍

[@davenport2000, 第15至19章] 是带有不依赖于$q$的常数的证明的范本。[@montgomeryvaughan2007, 第5、12、13和15章] 包含更多形式的 Perron 公式、光滑公式以及关于振荡的定理。[@ingham1932, 第4和5章] 证明了 Littlewood 定理。[@titchmarsh1986, 第9章] 有更多关于$N(T)$和$S(T)$的内容。[@edwards1974] 紧密跟随 Riemann 和 von Mangoldt。

Mathlib [@mathlib2026] 包含零点集`riemannZetaZeros`、定理`IsCompact.inter_riemannZetaZeros_finite`以及$\frac{\zeta'}{\zeta}$的函数方程`logDeriv_riemannZeta_one_sub`。我们在其中没有找到 Perron 公式、零点计数或显式公式。本章的 Lean 模块将是`Math3/T3/Ch07ExplicitFormula.lean`。
