---
title: 本章小结
---

- 把$f \in L^1(\mathbb{R})$周期化得$f_{\mathrm{per}}(x) = \sum_n f(x + n)$（@def:psum-periodization），其傅里叶系数为$\hat f(k)$（@prop:psum-periodization-coefficients）。圆上的热核是周期化后的高斯函数，所以是正的（@prop:psum-heat-positive）。
- 当$f$连续，且$f$和$\hat f$都比$\frac{1}{|x|}$衰减得更快（按幂次）时，泊松求和公式$\sum_n f(n) = \sum_k \hat f(k)$成立（@thm:psum-poisson）。它给出$\sum_n \frac{1}{1 + n^2} = \pi \coth \pi$（@prop:psum-coth）；没有衰减条件时，它可能不成立（@ex:psum-failure）。
- 设格点为$L$，其对偶格点为$L^*$（@def:psum-lattice-dual），则$\sum_{v \in L} f(v) = \frac{1}{\operatorname{vol}(L)} \sum_{w \in L^*} \hat f(w)$（@thm:psum-lattice）。
- theta函数满足$\vartheta(\frac1t) = \sqrt t \, \vartheta(t)$（@thm:psum-theta），在两个复变量的情形下也有类似结论（@prop:psum-theta-two）。所以最多用七项就能算出它（@alg:psum-theta）。
- 二次 Gauss 和为$G(N) = \frac{(1 + i)(1 + i^{-N})}{2} \sqrt N$（@prop:psum-gauss-sum）。
- 若函数在$[-\frac W2, \frac W2]$上带限（@def:psum-band-limited），则它是$f(\frac nW) \operatorname{sinc}(Wx - n)$的和（@thm:psum-sampling）。采样率较低时，频率$\xi + kW$会叠加在一起（@cor:psum-aliasing）。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $f_{\mathrm{per}}$ | $f$的周期化，即$f(x + n)$对整数$n$求和 | @sec:psum-periodization |
| $\operatorname{vol}(L)$ | 格点$L$的一个基本格的体积 | @sec:psum-formula |
| $L^*$ | $L$的对偶格点，即由所有满足下列条件的向量$w$组成：对$L$中的每个$v$，$w \cdot v$都是整数 | @sec:psum-formula |
| $\vartheta(t)$ | theta函数，即$e^{-\pi n^2 t}$对整数$n$求和 | @sec:psum-theta |
| $G(N)$ | 二次高斯和，即$e^{2\pi i n^2/N}$对$n \bmod N$求和 | @sec:psum-zeta |
| $\operatorname{sinc}(u)$ | 函数$\sin(\pi u)/(\pi u)$，在0处取值为1 | @sec:psum-sampling |
