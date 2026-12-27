---
title: 本章小结
---

- 半单$L$在$\mathbb{C}$上的托尔子代数由半单元素组成。它是阿贝尔的（@prop:rtsp-toral-abelian），且极大的托尔子代数不是$0$（@lem:rtsp-toral-exists）。
- 每一个$L$-模都是一个托尔子代数的权重空间的直和（@prop:rtsp-weight-decomposition），并且$L_\alpha V_\mu \subseteq V_{\mu + \alpha}$（@prop:rtsp-additive）。
- 极大托尔子代数$H$等于它自己的中心化子（@thm:rtsp-centralizer）。因此它是卡坦子代数，且$\kappa$在$H$上非退化（@cor:rtsp-form-on-h）。
- $L = H \oplus \bigoplus_{\alpha \in \Phi} L_\alpha$，并且$\kappa$只把$L_\alpha$与$L_{-\alpha}$配对（@prop:rtsp-decomposition）。
- 每个根$\alpha$都有一个三元组$e_\alpha, h_\alpha, f_\alpha$和一个$\mathfrak{sl}_2$的副本（@thm:rtsp-sl2-of-root）。根空间的维数是$1$，并且$\Phi$中$\alpha$的倍数只有$\pm\alpha$（@thm:rtsp-dim-one）。
- $\beta$沿$\alpha$的弦没有空隙，$\beta(h_\alpha) = r - q$，并且当$\alpha + \beta$是根时$[L_\alpha, L_\beta] = L_{\alpha + \beta}$（@prop:rtsp-string）。
- 实根的张成空间$E$是一个实维数为$\dim_{\mathbb{C}} H$的欧几里得空间，根的反射将$\Phi$映射到$\Phi$（@thm:rtsp-euclidean）。
- $\mathfrak{sl}_{n+1}$、$\mathfrak{so}_{2n+1}$、$\mathfrak{sp}_{2n}$和$\mathfrak{so}_{2n}$的根列在@prop:rtsp-classical-roots表中。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $\varepsilon_i$ | 给出对角矩阵第$i$个对角元的函数，即对角矩阵的一个权重 | @sec:rtsp-weights |
| $V_\mu$ | 模$V$中关于托尔子代数$H$的权重$\mu$的权重空间 | @sec:rtsp-weights |
| $L_\alpha$ | 伴随模中的权重$\alpha$的权重空间；当$\alpha$是根时，它就是根空间 | @sec:rtsp-weights |
| $C_L(K)$ | 子集$K$在李代数$L$中的中心化子 | @sec:rtsp-cartan |
| $N_L(K)$ | 李代数$L$的子代数$K$的正规化子 | @sec:rtsp-cartan |
| $t_\lambda$ | 在Killing形式下代表$H$上线性函数$\lambda$的$H$中的元素 | @sec:rtsp-cartan |
| $\Phi$ | 一个半单李代数关于 $H$ 的根的集合 | @sec:rtsp-decomposition |
| $h_\alpha$ | 根$\alpha$的余根，即满足$\alpha(h_{\alpha}) = 2$的$t_{\alpha}$的倍数 | @sec:rtsp-sl2 |
| $S_\alpha$ | $\mathfrak{sl}_2$的属于根$\alpha$的副本 | @sec:rtsp-sl2 |
| $\langle \beta, \alpha \rangle$ | 两个根的整数$\beta(h_{\alpha}) = 2(\beta, \alpha)/(\alpha, \alpha)$ | @sec:rtsp-euclidean |
| $E$ | 根的实张成空间，其内积由Killing形式给出 | @sec:rtsp-euclidean |
