---
title: 李子群
---

稠密直线$L_{\sqrt 2}$不是闭的，但性质并不恶劣。它是李群$\mathbb{R}$在单射同态下的像。由于每个子代数都属于这样一个子群（第四章），这类子群经常出现。它们需要一个自己的名称。

::: definition def:gsub-lie-subgroup (李子群) {lean="none: the definition uses immersed submanifolds, which Mathlib does not have"}
李群$G$的一个**李子群**是一个子群$H$，它带有拓扑和光滑结构，使$H$成为李群，且包含映射$H \to G$是浸入。
:::

$H$的拓扑不必是子空间拓扑，它的开集可以更多。在$L_{\sqrt 2}$上我们采用$\mathbb{R}$的拓扑。于是返回序列在$T^2$中趋于$(0, 0)$，但在$L_{\sqrt 2}$中不收敛。用G4的话说，$H$是浸入子流形。闭子群是李子群，依据@thm:gsub-closed-subgroup。

如果$F \colon K \to G$是任意的单射李群同态，那么$F$是浸入（@prop:gliea-constant-rank）。因此$F(K)$是李子群，其光滑结构取自$K$。

::: proposition prop:gsub-embedded-closed (嵌入意味着闭) {lean="none: the statement uses Lie subgroups, which this library has not defined yet"}
设$H$是$G$的李子群，其中$H$的拓扑有可数基。那么$H$是$G$的嵌入子流形，当且仅当$H$是$G$的闭子集。
:::

::: proof
设$H$是闭的。由@thm:gsub-closed-subgroup可知，存在一个元素相同、并且是嵌入子流形的李群$H'$。包含映射$H \to G$是到$H'$中的光滑映射，因此恒等映射$H \to H'$是光滑的（@thm:sie-immersed-smooth）。它是李群之间的双射同态，并且$H$有可数基。因此由@cor:gliea-bijective可知它是微分同胚。

设$H$是嵌入的。在$e$处的切片图中，我们可以看到$G$的开集$U \ni e$，使得$H \cap U$在$U$中是闭的。设$x$在闭包$\bar H$中。集合$xU^{-1}$是$x$的邻域，因此它包含某个$h \in H$。把$h = xu^{-1}$写成$u \in U$。那么$u = h^{-1}x$在$\bar H$中，因为$\bar H$是子群。所以$u$是$U$中的点，并且是$H$的序列的极限。从某项起，该序列落在$U$中，因为$U$是开集。由于$H \cap U$在$U$中是闭的，我们得到$u \in H$，从而$x = hu \in H$。
:::

这个证明说明了更多。一个子群若在其中一点附近是闭的，那么它处处是闭的，因为平移可以把$e$处的图景搬到每个点。

::: pitfall pit:gsub-countable
没有可数基时这个结论不对。如果不要求有可数基，带离散拓扑的群$\mathbb{R}$是维数为$0$的流形。它在通常的$\mathbb{R}$中的包含是单射浸入，并且像是闭的，但它不是嵌入。本书中每个流形都有可数基。哪里用到这个假设，我们就在哪里注明。
:::

::: check chk:gsub-lie-subgroups
1. 兰兰，李群$L_{\sqrt 2}$的哪些开集不能写成$L_{\sqrt 2} \cap U$的形式，其中$U$是$T^2$中的开集？请举一个例子。
2. $\mathbb{Q}$带离散拓扑时，是$\mathbb{R}$的李子群吗？它的李代数是什么？
3. 设$F \colon K \to G$是单射的李群同态，其中$K$是紧的。证明$F(K)$是嵌入子流形。
:::
