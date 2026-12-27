---
title: 群图
---

对于合并（amalgam），树的商图是一条边；对于HNN扩张，商图是一个环。现在我们任取一个图，在每个顶点和每条边上各放一个群，再把它们粘合起来。

::: definition def:bsth-graph-of-groups (群图)
**群图**$(\mathcal{G}, Y)$是一个图$Y$，每个顶点$v$对应一个群$G_v$，每条边$e$对应一个群$G_e$，并且每条边对应两个单同态$\alpha_e \colon G_e \to G_{e_-}$和$\omega_e \colon G_e \to G_{e_+}$。
:::

::: definition def:bsth-fundamental-group (群图的基本群)
**群图的基本群**用$Y$的一个极大树$Y_0$来定义。群$\pi_1(\mathcal{G}, Y_0)$由所有群$G_v$以及$Y$的每条边$e$对应的一个字母$t_e$生成，并满足关系
$$ t_e \, \omega_e(c) \, t_e^{-1} = \alpha_e(c) \quad \text{for } c \in G_e , \qquad t_e = 1 \quad \text{for each edge } e \text{ of } Y_0 . $$ {#eq:bsth-relations}
:::

如果$Y$是一条两端不同的边，那么$t_e = 1$，并且该群是合并（amalgam）$G_{e_-} *_{G_e} G_{e_+}$。如果$Y$是一个环，那么该群是$G_v$的HNN扩张，其中$C = \omega_e(G_e)$且$D = \alpha_e(G_e)$。如果所有群都是平凡群，就得到图$Y$的基本群，即$Y_0$之外的边上的自由群（@thm:svk-graph-free）。

::: example ex:bsth-graph (三个顶点和四条边)
@fig:bsth-graph显示了一个群图，其顶点群为$\langle x \rangle \cong \mathbb{Z}/4$、$\langle y \rangle \cong \mathbb{Z}/6$和$\langle z \rangle \cong \mathbb{Z}/3$。极大树包含边$e_1$和$e_2$，它们给出关系$x^2 = y^3$和$y^2 = z$。边$e_3$的群是平凡群，不给出关系。环$e_4$的群是$\mathbb{Z}/2$，给出关系$t_4x^2t_4^{-1} = x^2$。基本群是$\langle x, y, t_3, t_4 \mid x^4, y^6, x^2 = y^3, [t_4, x^2] \rangle$。
:::

::: figure fig:bsth-graph {fig=g17-bsth-graph width=0.75}
群图。粗边构成极大树，细边$e_3$和$e_4$给出稳定字母$t_3$和$t_4$。
:::

## 沿路径的词

为了同时研究所有图（包括无限图）的这个群，我们使用布里顿引理。设$P$为所有$G_v$的自由积。*路径群*$F(\mathcal{G})$由$P$和所有字母$t_e$生成，只包含@eq:bsth-relations中的第一类关系。它是$P$的HNN扩张，每条边对应一个稳定字母，对应同态映射$\omega_e(c) \mapsto \alpha_e(c)$。因此@thm:bsth-britton在其中成立。一个词
$$ g_0 \, t_{e_1}^{\varepsilon_1} \, g_1 \cdots t_{e_n}^{\varepsilon_n} \, g_n $$ {#eq:bsth-path-word}
如果带这些符号的边$e_1, \dots, e_n$是$Y$中经过顶点$v_0, \dots, v_n$的一条路径，并且对每个$k$都有$g_k \in G_{v_k}$，那么它是从$v_0$到$v_n$的*路径字*。

::: lemma lem:bsth-path-group (路径词) {lean="none: Mathlib has no graphs of groups"}
固定一个顶点$v_0$。则$\pi_1(\mathcal{G}, Y_0)$同构于$F(\mathcal{G})$中由从$v_0$到$v_0$的路径词给出的元素组成的子群。群$G_v$是$\pi_1(\mathcal{G}, Y_0)$的子群。如果一个从$v_0$到$v_0$的路径词在$\pi_1(\mathcal{G}, Y_0)$中等于$1$，那么它在$F(\mathcal{G})$中等于$1$。
:::

::: proof
对每个顶点$v$，令$p_v$为沿$Y_0$中从$v_0$到$v$的约化路径上的字母$t_e^{\pm 1}$的乘积。我们对$g \in G_v$定义$\sigma(g) = p_v g p_v^{-1}$，并定义$\sigma(t_e) = p_{e_-} t_e \, p_{e_+}^{-1}$。对$Y_0$的一条边$e$，这给出$\sigma(t_e) = 1$，且第一类关系也成立。所以$\sigma$是同态$\pi_1(\mathcal{G}, Y_0) \to F(\mathcal{G})$。令$\rho$为反向的同态，把每个生成元映到自身。则$\rho(p_v) = 1$，所以$\rho\sigma$是恒等映射，且$\sigma$是单射。在$G_v$上它是共轭，且$G_v \to P \to F(\mathcal{G})$是单射。所以$G_v$是$\pi_1(\mathcal{G}, Y_0)$的子群。

每个$\sigma(g)$和$\sigma(t_e)$都是从$v_0$到$v_0$的路径词。现在读取一个从$v_0$到$v_0$在$\pi_1(\mathcal{G}, Y_0)$中的路径词$w$，并应用$\sigma$。两个字母之间的因子$p_{v_k}^{-1}p_{v_k}$相互抵消，且$p_{v_0} = 1$。结果在$F(\mathcal{G})$中是$w$。这证明了另外两个结论。
:::

路径词构成的子群不依赖于$Y_0$。所以基本群在同构意义下不依赖于极大树，我们记作$\pi_1(\mathcal{G})$。

## Bass-Serre树

::: definition def:bsth-tree (Bass-Serre树)
设$G = \pi_1(\mathcal{G}, Y_0)$。**Bass-Serre树**$T(\mathcal{G})$是如下定义的图。对$Y$的每个顶点$v$，$G$中的陪集$gG_v$是顶点。对$Y$的每条边$e$，陪集$g\alpha_e(G_e)$是边。边$g\alpha_e(G_e)$从$gG_{e_-}$出发，到$gt_eG_{e_+}$结束。
:::

终点是明确定义好的，因为$\alpha_e(c)t_e = t_e\omega_e(c)$。群$G$从左边无反转地作用，商图是$Y$。稳定子是群$G_v$和$\alpha_e(G_e)$的共轭。对于一条边，我们得到第6.2节和第6.3节中的树。

::: theorem thm:bsth-graph-tree (Bass-Serre树是一棵树) {lean="none: Mathlib has no graphs of groups"}
$T(\mathcal{G})$是一棵树。
:::

::: proof
*连通。*顶点$G_v$和满足$e$的边$\alpha_e(G_e)$在$Y_0$中构成$Y_0$的一个副本$\tilde{Y}_0$，因为这些边满足$t_e = 1$。对$g \in G_v$，子树$\tilde{Y}_0$和$g\tilde{Y}_0$有公共顶点$G_v$。一条边连接$\tilde{Y}_0$和$t_e\tilde{Y}_0$。所以，对每个生成元$s$和每个$h \in G$，子树$h\tilde{Y}_0$和$hs\tilde{Y}_0$都在同一个分量中，因而只有一个分量。

*无回路。*取一条长度为$n \geq 1$的闭合约化路径。平移后，它从顶点$G_{v_0}$开始。从$hG_v$出发的边形如$hg\alpha_e(G_e)$，其中$g \in G_v$，它通向$hgt_eG_{e_+}$。终止于$hG_v$的边会回到$hgt_e^{-1}G_{e_-}$，其中$g \in G_v$。所以路径的顶点是$h_kG_{v_k}$，其中$h_0 = 1$和$h_{k+1} = h_kg_kt_{e_{k+1}}^{\varepsilon_{k+1}}$，且$g_k \in G_{v_k}$。路径是闭合的，所以$v_n = v_0$且$h_n \in G_{v_0}$。对$g_n = h_n^{-1}$，我们得到形如@eq:bsth-path-word的路径词，它在$G$中等于$1$。由@lem:bsth-path-group，它在$F(\mathcal{G})$中等于$1$，所以它含有一个夹点，例如$t_eg_kt_e^{-1}$，其中$g_k = \omega_e(c)$。于是路径先沿边$h_{k-1}g_{k-1}\alpha_e(G_e)$向前，再沿边$h_{k-1}g_{k-1}t_eg_kt_e^{-1}\alpha_e(G_e)$向后。由于$t_eg_kt_e^{-1} = \alpha_e(c)$，这两条边相同，所以路径不是约化的。另一种夹点类似。
:::

::: check chk:bsth-graphs
1. 设$Y$是一条边，其顶点群为$\mathbb{Z}/2$和$\mathbb{Z}/2$，边群为平凡群。得到哪个群以及哪棵树？
2. 设$Y$是一条具有两条边且边群平凡的路径$v_1, v_2, v_3$。$\pi_1(\mathcal{G})$是什么？
3. 根据群图计算$T(\mathcal{G})$中顶点$G_v$的价数。
:::
