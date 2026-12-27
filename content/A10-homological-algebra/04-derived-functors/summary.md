---
title: 本章小结
---

- 左正合函子$F$的导出函子，对于单射分解$A \to I$，由$R^iF(A) = H^i(F(I))$给出（@def:drvf-right）。它们与$I$、$R^0F = F$的选取无关，且在正次数上对单射对象取值为$0$（@prop:drvf-independent）。
- 短正合序列自然地导出一个长正合序列，其中包含$\delta\colon R^iF(C) \to R^{i+1}F(A)$（@thm:drvf-long-exact）。
- 一个在正度上可消去的δ函子是万能的（@thm:drvf-universal）。因此，两个具有长正合序列的理论，若在度$0$处一致且都可消去，则它们相同。
- 由$F$-无环对象构成的分解可计算$R^iF$（@thm:drvf-acyclic）。正合序列中间的无环对象会使次数发生移动（@prop:drvf-shifting）。
- 对于模的塔，$R^1\lim$是$\Delta$的余核，且当$i \geq 2$时$R^i\lim = 0$（@thm:drvf-lim）。在Mittag-Leffler条件下它是$0$（@prop:drvf-mittag-leffler）。在$\mathbb{Z}$上乘以$p$时，它是$\mathbb{Z}_p/\mathbb{Z}$。
- 复形极限的上同调（映射为满射）介于$R^1\lim H^{i-1}$与$\lim H^i$之间（@thm:drvf-milnor）。
- $H^i(X, \mathcal{F})$是整体截面的导出函子。正次数的类在每个点附近为$0$（@prop:drvf-locally-zero）。松弛层是无环的（@thm:drvf-flasque）。
- 两个开集，或两个闭集，若覆盖$X$，则给出一个Mayer-Vietoris序列（@thm:drvf-mayer-vietoris，@prop:drvf-mayer-vietoris-closed）。
- 对常层，区间在正次数上没有上同调（@thm:drvf-interval），而圆的$H^1(S^1, A) \cong A$（@prop:drvf-circle）。

## 符号

| 符号 | 含义 | 节 |
| --- | --- | --- |
| $R^iF$ | 左正合函子$F$的第$i$次右导出函子 | @sec:drvf-derived |
| $L_iF$ | 右正合函子$F$的第$i$次左导出函子 | @sec:drvf-derived |
| $R^1\lim M_n$ | 模的塔的极限的一阶导出函子 | @sec:drvf-lim |
| $\Gamma(X, \mathcal{F})$ | 空间$X$上层的整体截面群 | @sec:drvf-sheaf |
| $\mathcal{F}\vert_Y$ | 空间$X$上的层沿子空间$Y$的包含映射的逆像 | @sec:drvf-sheaf |
| $H^i(X, \mathcal{F})$ | 空间以层为系数的上同调 | @sec:drvf-sheaf |
