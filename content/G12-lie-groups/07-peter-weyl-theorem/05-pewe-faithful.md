---
title: 忠实的表示
---

每个紧李群都是矩阵群吗？对非紧李群，答案是否定的：$SL(2, \mathbb{R})$的万有覆盖是一个反例（@thm:lcor-not-matrix）。对紧群，答案由@thm:pewe-peter-weyl的第3部分得出。

::: definition def:pewe-faithful (忠实表示)
紧群$G$的**忠实表示**是指只有$e$作用为恒等表示的表示。
:::

::: lean def:pewe-faithful
:::

表示的核是闭正规子群。如果$K_1$和$K_2$分别是$V_1$和$V_2$的核，那么$K_1 \cap K_2$是$V_1 \oplus V_2$的核。所以我们不断添加表示，直到核小到我们想要的程度。

::: lemma lem:pewe-small-kernel (小核) {lean="none: the proof needs the Peter-Weyl theorem, which this library has not stated yet"}
设$U$是紧群$G$中点$e$的一个邻域。则存在$G$的一个表示，其核包含于$U$。
:::

::: proof
可以设$U$是开集。对每个$x \in G \setminus U$，存在表示$V_x$，使得$x$作用不为恒等；在$x$附近的所有点也都如此。集合$G \setminus U$是紧的，所以有限个$V_{x_1}, \dots, V_{x_r}$就足以覆盖其所有点。再加上平凡表示$\mathbb{C}$。表示$\mathbb{C} \oplus V_{x_1} \oplus \dots \oplus V_{x_r}$的核不含$G \setminus U$中的任何点。
:::

对于李群，我们可以达到核 $\{e\}$，因为子群的降链会终止。

::: lemma lem:pewe-chain (降链) {lean="none: the proof needs the closed subgroup theorem, which this library has not stated yet"}
设$H_1 \supseteq H_2 \supseteq H_3 \supseteq \cdots$是紧李群的闭子群。则对所有的充分大的$j$都有$H_j = H_{j+1}$。
:::

::: proof
每个$H_j$都是紧李群（@thm:gsub-closed-subgroup），有维数和有限个连通分支。维数不增加，所以当$j \ge j_0$时维数保持不变。于是由@eq:gsub-algebra知这些$H_j$的李代数相等。$e$的连通分支也相同，它们由指数映射生成（@lem:lgp-generated）。设$H^\circ$为这个公共的连通分支。当$j \ge j_0$时，$H_j$的连通分支是$H^\circ$在$H_j$中的陪集，其个数不增加。当个数不变时，这些群就相等。
:::

::: corollary cor:pewe-faithful (紧李群是矩阵群) {lean="none: the proof needs the Peter-Weyl theorem, which this library has not stated yet"}
每个紧李群$G$都有忠实表示。所以$G$同构于某个$U(n)$的闭子群。
:::

::: proof
设$H_1 = G$，从平凡表示$V_0 = \mathbb{C}$开始。若$H_j \ne \{e\}$，取$g \ne e$属于$H_j$，并取一个使$g$作用不为恒等的表示$V_j$。令$H_{j+1}$为$V_j$在$H_j$上的核。它是闭子群，且严格小于$H_j$。由@lem:pewe-chain知，这个过程会停止，而且只能停在某个$H_{r+1} = \{e\}$处。于是$V = V_0 \oplus \dots \oplus V_r$是忠实的。

$V$的关于不变标量积的标准正交基给出一个单射连续同态$\rho \colon G \to U(n)$。其像是紧的，因而是闭子群，也是李群。映射$\rho \colon G \to \rho(G)$是从紧空间到度量空间的连续双射，所以其逆连续。由@thm:gexp-continuous-smooth知两个同态都是光滑的。
:::

::: example ex:pewe-chain ($U(1) \times U(1)$中的链)
群$U(1) \times U(1)$有特征$z^aw^b$，其中$a, b \in \mathbb{Z}$。依次加入特征$z^2w^{-2}$、$zw^{-1}$、$w^4$和$z$。其核依次为
$$ \{z = \pm w\} \supset \{z = w\} \supset \{z = w, \; w^4 = 1\} \supset \{(1, 1)\} . $$ {#eq:pewe-chain}
维数与连通分支个数的数对，对整个群是$(2, 1)$，然后依次是$(1, 2)$、$(1, 1)$、$(0, 4)$和$(0, 1)$（@fig:pewe-chain）。维数下降时，连通分支的个数可能上升。
:::

::: figure fig:pewe-chain {fig=g12-pewe-chain width=1.0}
$U(1) \times U(1)$环面上的@eq:pewe-chain链，画成对边粘合的方形：两条闭曲线、一条闭曲线、四个点、一个点。黑点是单位元。
:::

去掉"Lie"这个词，推论就不成立。在$\mathbb{Z}_p$中，每个表示的核都有$\ne \{0\}$（@ex:pewe-p-adic）。问题在于$\mathbb{Z}_p$在$0$的每个邻域中都有非平凡子群。如第2章所述，若$e$的某个邻域中除$\{e\}$外不含别的子群，则称$G$没有小子群。

::: corollary cor:pewe-compact-lie (没有小子群的紧群) {lean="none: the proof needs the Peter-Weyl theorem, which this library has not stated yet"}
设$G$是一个没有小子群的紧致群。则$G$作为拓扑群与某个$U(n)$的闭子群同构。因此$G$是李群。
:::

::: proof
设$U$是$e$的一个邻域，且其中不含除$\{e\}$以外的子群。由@lem:pewe-small-kernel可知，某个表示在$U$中具有核。核是一个子群，因此它是$\{e\}$。如同上一证明一样，这给出了$G$到$U(n)$的一个闭子群的同胚，而该闭子群是根据@thm:gsub-closed-subgroup的李群。
:::

反之，李群没有小子群（@prop:gexp-no-small-subgroups）。该推论是@thm:gexp-gleason-yamabe中第2部分的紧致情形，该内容在第二章中未加证明地陈述。

::: check chk:pewe-faithful
1. $SU(2)$的哪些表示$V_m$是忠实的？
2. 给出$U(1) \times U(1)$的维数最小的忠实表示。
3. 一个紧致李群$G$有一个忠实的不可约表示。你知道$G$的中心是什么吗？
:::
