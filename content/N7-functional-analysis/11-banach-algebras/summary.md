---
title: 本章小结
---

- 绝对收敛的傅里叶级数构成维纳代数 $W$，以及 $\lVert f g \rVert_W \le \lVert f \rVert_W \lVert g \rVert_W$（@eq:gelf-product）。$1/(2 + \cos t)$的系数是 $(-r)^{|n|} / \sqrt3$，具有 $r = 2 - \sqrt3$（@eq:gelf-two-plus-cos）。
- Banach代数具有一个满足$\lVert a b \rVert \le \lVert a \rVert \lVert b \rVert$（@def:gelf-banach-algebra）的乘法。其可逆元素构成一个开集（@prop:gelf-units-open）。每个谱都是非空且紧致的（@prop:gelf-spectrum），并有Gelfand公式用于$r(a)$（@prop:gelf-radius）。Banach除法代数是$\mathbb{C}$（@thm:gelf-mazur）。
- 特征具有范数$1$（@lem:gelf-character-norm）。它们的核是极大理想，且当没有任何特征在$a$上为零时$a$可逆（@prop:gelf-maximal）。特征空间是紧的（@thm:gelf-compact-space）。对$C(K)$，它是$K$（@prop:gelf-ck-characters）；对$\ell^1(\mathbb{Z})$，它是圆（@prop:gelf-l1-characters）；对$\ell^1(\mathbb{N})$和$\mathcal{A}(\mathbb{D})$，它是闭圆盘（@prop:gelf-disc）。
- Gelfand变换是映入$C(\Delta(A))$的同态，$\hat{a}$的值域是$\sigma(a)$，且$\lVert \hat{a} \rVert_\infty = r(a)$（@thm:gelf-transform）。对$\ell^1(\mathbb{Z})$，它是傅里叶级数，这给出维纳引理（@thm:gelf-wiener）。$1/f$的系数用快速傅里叶变换（FFT）计算（@alg:gelf-inverse）。
- 在C*-代数中，$\lVert a^* a \rVert = \lVert a \rVert^2$（@def:gelf-c-star）。自伴元素的谱是实的，且对正规$a$有$r(a) = \lVert a \rVert$（@prop:gelf-self-adjoint-real）。有单位的交换C*-代数是$C(\Delta(A))$（@thm:gelf-naimark）。
- 对于一个正常算子$T \in B(H)$，存在唯一的等距映射$f \mapsto f(T)$将$C(\sigma(T))$映射到$C^*(T)$，该映射保持运算，并将$z$映射到$T$（@thm:gelf-functional-calculus）。它满足$\sigma(f(T)) = f(\sigma(T))$（@prop:gelf-spectral-mapping）。它给出正算子的平方根以及极分解（@prop:gelf-square-root）。
- 对$g \in C[0, 1]$，$M_g = g(M)$和$\sigma(M_g) = g([0, 1])$（@cor:gelf-multiplication）。$L^1(\mathbb{R})$的特征是傅里叶变换的取值。维纳陶伯定理配上$\zeta(1 + i t) \ne 0$，给出素数定理。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $W$ | 绝对收敛傅里叶级数的维纳代数 | @sec:gelf-examples |
| $\ell^1(\mathbb{Z})$ | 在$\mathbb{Z}$上的可求和序列，配备卷积运算 | @sec:gelf-algebras |
| $\mathcal{A}(\mathbb{D})$ | 圆盘代数 | @sec:gelf-algebras |
| $\mathbb{T}$ | 复数模为1的圆群 | @sec:gelf-algebras |
| $\Delta(A)$ | 交换Banach代数的特征空间 $A$ | @sec:gelf-characters |
| $\hat{a}$ | 兰兰的Gelfand变换为 $a$ | @sec:gelf-transform |
| $a^*$ | 兰兰对Banach *-代数的反自同态作用于 $a$ | @sec:gelf-c-star |
| $C^*(T)$ | 由$T$生成的$C^*$-代数 | @sec:gelf-c-star |
| $f(T)$ | 正规算子的连续函数演算 $T$ | @sec:gelf-functional-calculus |
| $\sqrt{T}$ | 正定算子的正平方根 $T$ | @sec:gelf-functional-calculus |
