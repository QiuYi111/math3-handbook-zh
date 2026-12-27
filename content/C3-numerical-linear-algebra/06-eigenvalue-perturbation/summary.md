---
title: 本章小结
---

- 简单特征值大约移动 $\kappa(\lambda) \lVert E \rVert$，特征向量大约移动 $\lVert E \rVert$（在特征值间隙上，见 @def:ept-left-eigenvector、@alg:ept-eigencondition）。
- Bauer-Fike 定理用 $\kappa(V) \lVert E \rVert$ 限制移动量，Henrici 定理用偏离正规性限制，需取 $n$ 次根（@def:ept-departure，@thm:ept-henrici）。
- 埃尔米特矩阵的特征值最多移动 $\lVert E \rVert$，平方和最多移动 $\lVert E \rVert_F$。瑞利商与某个特征值之差不超过 $\lVert r \rVert$，在间隙上不超过 $\lVert r \rVert^{2}$（@thm:ept-hoffman-wielandt，@prop:ept-residual，@prop:ept-kato-temple）。
- 不变子空间最多转动 $\lVert E \rVert$，这是相对其他特征值间隙而言的，用主角来度量（@def:ept-canonical-angles，@thm:ept-davis-kahan）。
- 伪谱 $\Lambda_\varepsilon(A)$ 包含所有满足 $\lVert E \rVert < \varepsilon$ 的 $A + E$ 的特征值，这里 $\sigma_{\min}(z I - A) < \varepsilon$（@thm:ept-pseudospectra，@prop:ept-normal-pseudospectra，@alg:ept-pseudospectra-grid）。
- 值域是凸的，并包含特征值。对于 $2 \times 2$ 矩阵，它是一个椭圆盘（@prop:ept-spectrum-in-field，@prop:ept-elliptical-range，@thm:ept-toeplitz-hausdorff，@alg:ept-field-boundary）。
- 数值横坐标是 $\lVert e^{tA} \rVert$ 的初始增长速率。Kreiss 常数从下方限制 $\sup_k \lVert A^k \rVert$，并从上方限制它，至多差因子 $e n$（@thm:ept-kreiss）。

## 符号表

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $\operatorname{dep}(A)$ | $A$ 的偏离正规性 | @sec:ept-normality |
| $\Theta(\mathcal{X}, \mathcal{Y})$ | $\mathcal{X}$ 与 $\mathcal{Y}$ 之间主角构成的对角矩阵 | @sec:ept-subspaces |
| $\Lambda_\varepsilon(A)$ | $A$ 的 $\varepsilon$-伪谱 | @sec:ept-pseudospectra |
| $W(A)$ | $A$的值域 | @sec:ept-field |
| $\omega(A)$ | $A$的数值本征值 | @sec:ept-field |
| $K(A)$ | $A$ 的 Kreiss 常数 | @sec:ept-field |
