---
title: 本章小结
---

- 高斯曲率是 $K = \det W_{\mathbf{p}} = k_1k_2$，平均曲率是 $H = \frac12\operatorname{tr} W_{\mathbf{p}} = \frac12(k_1 + k_2)$（@def:gcv-gauss-curvature，@def:gcv-mean-curvature）。在坐标图 $K = (eg - f^2)/(EG - F^2)$ 和 $H = (eG - 2fF + gE)/(2(EG - F^2))$（@thm:gcv-formulas）中。$K$的符号与法向无关，主曲率是 $H \pm \sqrt{H^2 - K}$（@prop:gcv-principal-from-kh）。
- 一个图形 $z = h(u, v)$ 有 $K = (h_{uu}h_{vv} - h_{uv}^2)/w^4$（@prop:gcv-graph）。在何处表面位于其切平面的一侧，何处又穿过该切平面（$K > 0$、$K < 0$、@thm:gcv-local-shape）。
- 以单位速度运动（弧长参数化）的轮廓生成的旋转曲面有$K = -\varphi''/\varphi$（@prop:gcv-revolution）。一段区域的总曲率$\iint K\,dA$（@def:gcv-total-curvature）为$-2\pi(\varphi'(b) - \varphi'(a))$。球面有$4\pi$，环面在外侧有$4\pi$，内侧有$-4\pi$，总共为$0$（@prop:gcv-torus-total）。
- $\mathbf{N}_u \times \mathbf{N}_v = K\,\mathbf{x}_u \times \mathbf{x}_v$（@lem:gcv-normal-cross），所以$\lvert K(\mathbf{p}) \rvert$是高斯像面积与一个小区域面积之比的极限（@thm:gcv-area-ratio）。这是高斯的定义。
- 每个紧致曲面上都存在一点，使得$K > 0$（@thm:gcv-compact-elliptic）。所以没有任何紧致曲面处处有$K \le 0$，也没有任何紧致曲面是极小的（@cor:gcv-no-compact-nonpositive，@cor:gcv-no-compact-minimal）。
- 平行曲面$\mathbf{x} + t\mathbf{N}$（@def:gcv-parallel-surface）的面积元乘以$1 - 2Ht + Kt^2$，主曲率分别为$k_i/(1 - tk_i)$（@prop:gcv-parallel）。对于紧致曲面，平行曲面的面积与层体积是关于$t$的多项式，其系数为$A$、$\iint H\,dA$和$\iint K\,dA$，这就是斯泰纳公式（@thm:gcv-steiner）。
- 在三角网格上，顶点处的角度亏量$D_i = 2\pi - \sum\theta_j$除以该顶点处三角形面积的三分之一，近似等于$K$（@def:gcv-angle-defect）。面积的梯度由余切公式给出（@prop:gcv-cotangent），且$\mathbf{L}_i/A_i$近似于$2H\mathbf{N}$。在环面的正则网格上，两种误差都按$1/n^2$衰减，但在不规则网格上，它们在单个顶点处不一定这样衰减（@alg:gcv-discrete）。
