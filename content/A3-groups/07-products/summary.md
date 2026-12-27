---
title: 本章小结
---

- 直积$G \times H$逐位相乘，而$(g, h)$的阶为$\operatorname{lcm}(|g|, |h|)$（@prop:sdp-order-lcm）。对于$\gcd(m, n) = 1$，有$\mathbb{Z}/mn \cong \mathbb{Z}/m \times \mathbb{Z}/n$（@thm:sdp-crt）和$U(mn) \cong U(m) \times U(n)$（@cor:sdp-units-crt）。
- 一个群是若干个正规子群$H$和$K$与$H \cap K = \{e\}$及$HK = G$的内部直积，然后$G \cong H \times K$（@thm:sdp-internal-direct）。例如$D_6 \cong S_3 \times \mathbb{Z}/2$（@prop:sdp-hexagon）。
- 一个作用$\varphi \colon H \to \operatorname{Aut}(N)$给出半直积$N \rtimes_\varphi H$与$(n_1, h_1)(n_2, h_2) = (n_1 \varphi_{h_1}(n_2), h_1 h_2)$（@thm:sdp-semidirect-group）。一个具有正规子群$N$和补子群$H$的群是$N \rtimes H$，其中$H$通过共轭作用（@thm:sdp-internal-semidirect）。
- 例如：$D_n \cong \mathbb{Z}/n \rtimes \mathbb{Z}/2$（@prop:sdp-dihedral），$S_n \cong A_n \rtimes \mathbb{Z}/2$，仿射群$\mathbb{Z}/p \rtimes U(p)$，以及平面的等距变换群$\mathbb{R}^2 \rtimes \mathrm{O}(2)$。
- 由$N$和$H$的自同构互相关联的扭曲给出同构的乘积（@prop:sdp-isomorphic-twists）。对于素数$p < q$，当$p \nmid q - 1$时，阶为$pq$的群有一个；当$p \mid q - 1$时，有两个（@prop:sdp-order-pq）。
- $N$在$Q$上的扩张是一个群$G$，其中$N \trianglelefteq G$且$G/N \cong Q$。当$N$有补（@def:sdp-split）时，该扩张分裂。$\mathbb{Z}/4$和$Q_8$不分裂（@prop:sdp-q8-non-split）。阶与指数互素的正规子群总有补（@thm:sdp-schur-zassenhaus）。
- 缠绕积$G \wr H = G^n \rtimes H$让$H \leq S_n$置换$n$个$G$的副本（@def:sdp-wreath）。立方体的对称群$[-1, 1]^n$构成$\mathbb{Z}/2 \wr S_n$，其阶为$2^n n!$（@prop:sdp-hyperoctahedral-order）。魔方群是$(\mathbb{Z}/3 \wr S_8) \times (\mathbb{Z}/2 \wr S_{12})$中由三个不变量确定的指数为12的子群。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $N \rtimes_\varphi H$ | $N$与$H$由作用$\varphi$构成的半直积 | @sec:sdp-semidirect |
| $G \wr H$ | $G$被排列群$H$的缠绕积 | @sec:sdp-wreath |
