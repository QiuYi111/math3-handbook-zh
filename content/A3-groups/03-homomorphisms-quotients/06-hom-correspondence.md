---
title: 第二与第三同构定理
---

第一个同构定理有三个伴生定理。它们回答三个问题。用正规子群去“除”一个子群，会得到什么？一个商群的商群是什么？一个商群有哪些子群？

## 第二个同构定理

::: theorem thm:hom-second-isomorphism (第二个同构定理)
设$H$是子群，$N$是$G$的正规子群。那么$HN = \{hn : h \in H, n \in N\}$是$G$的子群，$N$在$HN$中是正规的，$H \cap N$在$H$中是正规的，并且
$$ HN/N \cong H/(H \cap N) . $$
:::

证明是 @exr:hom-second-proof。计划是将第一同构定理应用于映射 $H \to HN/N$、$h \mapsto hN$，该映射是满射，其核为 $H \cap N$。@fig:hom-diamond将四个子群画成一个菱形。定理指出，两条粗线所对应的商群是同构的。对于有限群，它给出 $|HN| = |H|\,|N|/|H \cap N|$，在 $N$为正规子群的情况下，结果为 @prop:cos-product-formula。

::: figure fig:hom-diamond {fig=a3-hom-diamond width=0.95}
第二同构定理的菱形图。左图：子群$HN$、$H$、$N$和$H \cap N$，两条粗边表示两个同构的商群。右图：$S_4$的情形，其中$H = S_3$是固定4的置换，$N = V$，两个商群的阶都是6。
:::

::: example ex:hom-s4-mod-v ($S_4$模$V$的商群)
在$S_4$中，设$N = V$，由@ex:hom-normal-examples知其为正规子群，设$H = S_3$为保持4不变的六个置换。$V$中的任一元素除$e$外，会移动所有点，因此$H \cap V = \{e\}$。于是$|HV| = 6 \cdot 4 / 1 = 24$，故$HV = S_4$。该定理给出
$$ S_4/V = HV/V \cong H/\{e\} \cong S_3 . $$
每个$V$的陪集恰好包含一个固定4的置换。包`quotient`的测试在$S_4$的表格中验证了这一点。
:::

## 第三个同构定理

::: theorem thm:hom-third-isomorphism (第三同构定理)
设$K$和$N$是$G$的正规子群，且$K \subseteq N$成立。则$N/K$是$G/K$的正规子群，且
$$ (G/K)/(N/K) \cong G/N . $$
:::

::: proof
商映射 $\pi_N : G \to G/N$ 的核是 $N$，它包含 $K$。由 @prop:hom-universal 可得一个同态映射 $\psi : G/K \to G/N$，满足 $\psi(aK) = aN$。它是满射，因为每一个 $aN$ 都是一个值。它的核是所有满足 $a \in N$ 的 $aK$ 的集合，即 $N/K$。因此 $N/K$ 是 $G/K$ 的正规子群，由 @prop:hom-kernel-normal 得出，且第一同构定理给出 $(G/K)/(N/K) \cong G/N$。
:::

例如，取$G = \mathbb{Z}$、$N = 4\mathbb{Z}$和$K = 12\mathbb{Z}$。该定理说明，$\mathbb{Z}/12$对4的倍数取模等于$\mathbb{Z}/4$，这一点我们在@ex:hom-quotients中手工求得。先除以$K$，再除以$N$的像，等价于一次性除以$N$。

## 商群的子群

::: theorem thm:hom-correspondence (对应定理)
设$N$是$G$的正规子群，商映射为$\pi : G \to G/N$。映射$H \mapsto H/N = \pi(H)$将包含$N$的$G$的子群$H$与$G/N$的子群之间建立双射。其逆映射将$G/N$的子群$\bar H$映为$\pi^{-1}(\bar H)$。该双射保持包含关系，保持指数，即$[G : H] = [G/N : H/N]$，且$H$在$G$中正规当且仅当$H/N$在$G/N$中正规。
:::

证明是 @exr:hom-correspondence-proof。图示是 @fig:hom-correspondence。在 $N = \langle 4 \rangle$ 的 $\mathbb{Z}/24$ 上有三个子群，分别是 $\langle 4 \rangle$、$\langle 2 \rangle$ 和 $\langle 1 \rangle$，商群 $\mathbb{Z}/4$ 恰好有三个子群，呈链状排列。其余的 $\mathbb{Z}/24$ 的格子结构在商群中无法看到。

::: figure fig:hom-correspondence {fig=a3-hom-correspondence width=0.95}
对应定理对于$G = \mathbb{Z}/24$和$N = \langle 4 \rangle$。左图：$\mathbb{Z}/24$的八个子群，其中包含$N$的三个子群已填色。右图：$(\mathbb{Z}/24)/N \cong \mathbb{Z}/4$的三个子群及其阶数。左图中的填色链与右图中的链相匹配。
:::

对应定理将关于商群的问题转化为关于$G$的问题。例如，包含$V$的$S_4$的子群与$S_4/V \cong S_3$的子群相对应，共有六个。$\{e\}$、$A_3$和$S_3$这三个正规子群是$S_3$的正规子群，分别对应于$V$、$A_4$和$S_4$这三个$S_4$的正规子群。

::: check chk:hom-correspondence
1. 哪些$\mathbb{Z}$的子群包含$12\mathbb{Z}$？将它们与$\mathbb{Z}/12$的子群匹配。
2. 将第二同构定理应用于$H = \langle 6 \rangle$和$N = \langle 4 \rangle$中的$\mathbb{Z}$，以加法形式表示。
3. 设 $N \trianglelefteq G$含 $[G : N] = 5$。有多少个 $G$ 的子群包含 $N$？
:::
