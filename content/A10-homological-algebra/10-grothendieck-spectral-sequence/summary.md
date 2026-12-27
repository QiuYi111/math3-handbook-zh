---
title: 本章小结
---

- 超导出函子将$R^nF$推广到有下界的复形（@def:grss-hyperderived）。卡特兰-艾伦伯格分解同时分解一个复形及其上边缘、上循环和上同调（@thm:grss-cartan-eilenberg）。
- 两个谱序列收敛于$R^{p+q}F(C)$。一个从$H^p(R^qF(C))$开始，另一个从$(R^pF)(H^q(C))$（@thm:grss-hyperderived）开始。
- 如果$F$将内射对象映射到$G$-无环对象，则$(R^pG)(R^qF(A)) \Rightarrow R^{p+q}(GF)(A)$（@thm:grss-grothendieck）。当$F$有正合左伴随时，这成立。
- 在左下角，$d_2$是两个连接态射的复合（@prop:grss-edges）。
- 对于正规子群$N$及其商群$Q$，有$H^p(Q, H^q(N, A)) \Rightarrow H^{p+q}(G, A)$（@thm:grss-lhs）。两条边是膨胀与限制（@cor:grss-inflation-restriction），且$Q$通过@eq:grss-action作用。
- 当阶互素时，只剩两条边（@prop:grss-coprime）。对于扩张类为$c$且核为交换群的扩张，超渡是同态$\varphi \mapsto -\varphi_\ast c$（@prop:grss-transgression）。
- 霍普夫公式是$H_2(G, \mathbb{Z}) \cong (R \cap [F, F])/[F, R]$（@thm:grss-hopf）。对于$C_m \times C_n$，这个群是$\mathbb{Z}/\gcd(m, n)$（@ex:grss-hopf-product）。
- 对于连续映射 $f\colon X \to Y$，我们有 $H^p(Y, R^qf_\ast\mathcal{F}) \Rightarrow H^{p+q}(X, \mathcal{F})$（@thm:grss-leray）。
- 对于一个开覆盖，我们有$\check{H}^p(\mathcal{U}, \mathcal{H}^q(\mathcal{F})) \Rightarrow H^{p+q}(X, \mathcal{F})$（@thm:grss-cech）。如果各交集在正次数上没有上同调，Čech 复形计算$H^p(X, \mathcal{F})$（@cor:grss-leray-cover）。在次数$1$，对所有覆盖的极限总是正确（@prop:grss-cech-h1）。
- 在伽罗瓦扩张的塔中，超渡决定哪些$L$上的布饶尔类来自$k$（@prop:grss-brauer）。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $\operatorname{inf}$ | 从商群到原群的膨胀 | @sec:grss-normal-subgroup |
| $[F, R]$ | 由$F$和$R$中元素的交换子生成的子群 | @sec:grss-hopf |
| $U_{i_0 \dots i_p}$ | 开覆盖的$p + 1$个集合的交集 | @sec:grss-leray |
| $\check{C}^p(\mathcal{U}, \mathcal{G})$ | 开覆盖的$p$次 Čech 上链，取值于预层 | @sec:grss-leray |
| $\check{H}^p(\mathcal{U}, \mathcal{G})$ | 开覆盖的$p$次 Čech 上同调，取值于预层 | @sec:grss-leray |
| $\mathcal{H}^q(\mathcal{F})$ | 层$\mathcal{F}$的群$H^q(V, \mathcal{F})$构成的预层 | @sec:grss-leray |
