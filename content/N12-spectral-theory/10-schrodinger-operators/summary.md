---
title: 本章小结
---

- 在$\mathcal{S}(\mathbb{R})$、$a = (x + \frac{d}{dx})/\sqrt 2$和$a^*$上，满足$[a, a^*] = 1$和$-\frac{d^2}{dx^2} + x^2 = 2a^*a + 1$（@prop:schr-ladder）。其闭包的谱为$\{ 2n + 1 \}$，具有以$\varphi_n$为特征向量的简单特征值（@cor:schr-oscillator-spectrum）。
- 振子的热核由梅尔赫公式（@thm:schr-mehler）给出，$e^{-t\bar H}$的迹为$1/(2 \sinh t)$（@prop:schr-mehler-trace）。
- 韦伊形式的规范对易关系（@def:schr-ccr）在单位等价意义下只有一个不可约解。在$\mathbb{R}^n$中，谐振子的本征值为$2N + n$，重数为$\binom{N + n - 1}{n - 1}$（@prop:schr-oscillator-n）。
- $L^2(S^2)$是球谐函数空间$\mathcal{H}_\ell$的正交和，维度为$2\ell + 1$（@thm:schr-spherical-harmonics）。径向算子通过$\tau_\ell = -\frac{d^2}{dr^2} + \frac{\ell(\ell + 1)}{r^2} + v(r)$（@prop:schr-radial-reduction）作用于$r^{-1} u(r) Y(\omega)$。
- $-\Delta - 1/|x| \ge -\frac14$，其基态为$e^{-|x|/2}$（@prop:schr-ground-state）。本征值为$-1/(4n^2)$，重数为$n^2$，本质谱为$[0, \infty)$（@thm:schr-hydrogen）。
- 特征向量满足$2\langle \psi, -\Delta\psi \rangle = \langle \psi, (x \cdot \nabla V) \psi \rangle$（@thm:schr-virial）。次数为$-\beta$的齐次势$0 < \beta < \frac32$在$[0, \infty)$中没有特征值（@cor:schr-no-positive）。
- $-\Delta - Z/|x| \ge -Z^2/4$；Kato定理中的常数对$V \in L^2 + L^\infty$给出了更差的界，Lieb-Thirring不等式则对负特征值之和（@sec:schr-stability）进行限制。
- 有限差分和 Sturm 二分法给出氢原子的能级：对$\ell = 0$，误差为$h^2/(64n^4)$（@alg:schr-radial-eigen）；三项递推给出 Hermite 函数（@alg:schr-hermite）。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $a$ | 消灭算符 | @sec:schr-ladder |
| $a^*$ | 创造算子，$a$的伴随算子 | @sec:schr-ladder |
| $\varphi_n$ | 第$n$个埃尔米特函数 | @sec:schr-ladder |
| $g_s$ | Hermite 函数的生成函数 | @sec:schr-mehler |
| $K_t(x, y)$ | $e^{-t\bar H}$的核，梅尔核 | @sec:schr-mehler |
| $P$, $Q$ | 动量与位置，韦伊关系中的成对变量 | @sec:schr-ccr |
| $P_\ell$ | 度为$\ell$的齐次多项式在$\mathbb{R}^3$上的 | @sec:schr-radial |
| $h_\ell$ | $P_\ell$中的调和多项式 | @sec:schr-radial |
| $\mathcal{H}_\ell$ | 度为$\ell$的球谐函数 | @sec:schr-radial |
| $Y_{\ell m}$ | 兰兰的正交基底为 $\mathcal{H}_\ell$ | @sec:schr-radial |
| $W$ | 径向约化中的幺正映射 | @sec:schr-radial |
| $\tau_\ell$ | 角动量的径向算符 $\ell$ | @sec:schr-radial |
| $u_{n\ell}$, $v_{n\ell}$ | 径向特征函数及其多项式因子 | @sec:schr-hydrogen |
| $\psi_{n\ell m}$ | 氢原子的特征向量 | @sec:schr-hydrogen |
| $T$ | 特征向量的动能 | @sec:schr-virial |
