---
title: 局部环与中山引理
---

在局部环上，中山引理把关于生成元的问题化为剩余域上的线性代数问题。A6 已证明它对任意环都成立（A6，@thm:jrad-nakayama）：如果$M$是有限生成的，且对雅各布森根$J$有$JM = M$，那么$M = 0$。在局部环上，$J$就是极大理想$\mathfrak{m}$。局部化使每个素理想都成为某个局部环的极大理想，因此该引理现在可用于$\operatorname{Spec} A$的每个点附近。

::: proposition prop:lclz-generators (素理想处的生成元)
设$M$是有限生成的$A$-模，$\mathfrak{p}$是素理想。生成$M_{\mathfrak{p}}$所需的$A_{\mathfrak{p}}$上最少元素个数为$\dim_{k(\mathfrak{p})} M_{\mathfrak{p}}/\mathfrak{p}M_{\mathfrak{p}}$。$M_{\mathfrak{p}}$中的元素生成这个模，当且仅当它们的像张成这个向量空间。
:::

::: proof
由@prop:lclz-local可知，环$A_{\mathfrak{p}}$是局部环，极大理想为$\mathfrak{p}A_{\mathfrak{p}}$，剩余域为$k(\mathfrak{p})$。模$M_{\mathfrak{p}}$由$M$的生成元的像生成。对$A_{\mathfrak{p}}$上的$M_{\mathfrak{p}}$应用 A6，@prop:jrad-minimal-generators和 A6，@cor:jrad-lift-generators。
:::

::: lean prop:lclz-generators
:::

这个向量空间也是$M \otimes_A k(\mathfrak{p})$。事实上，对于环$R$上的模$N$，有$N \otimes_R R/I \cong N/IN$；并且由 A6（@thm:injf-localization-tensor）可知，$M \otimes_A k(\mathfrak{p}) \cong M_{\mathfrak{p}} \otimes_{A_{\mathfrak{p}}} k(\mathfrak{p})$。因此，只要把表示矩阵化为$k(\mathfrak{p})$，就能算出个数。如果$M$有$n$个生成元和$P$的列生成它们之间的关系，那么$M \otimes_A k(\mathfrak{p})$就是$\bar P$的余核，其维数为$n - \operatorname{rank}\bar P$。A6 中的拟合理想（@def:talg-fitting-ideal）一次性记录了所有素理想处的这些秩。

::: proposition prop:lclz-fitting-generators (拟合理想计算局部生成元个数)
设$M$是有限生成的$A$-模，$\mathfrak{p}$为素数，$j \ge 0$。则$M_{\mathfrak{p}}$由$j$个元素生成，当且仅当$\operatorname{Fitt}_j(M) \not\subseteq \mathfrak{p}$。
:::

::: lean prop:lclz-fitting-generators
:::

证明如下。@exr:lclz-fitting-generators。它分两步。局部化保持展示，所以$\operatorname{Fitt}_j(M_{\mathfrak{p}}) = \operatorname{Fitt}_j(M)A_{\mathfrak{p}}$；并且由@lem:lclz-ideals可知，$A_{\mathfrak{p}}$恰好当$\operatorname{Fitt}_j(M) \not\subseteq \mathfrak{p}$时成立。在局部环上，将$M$表示在极小生成元组上。于是每个关系的系数都在$\mathfrak{m}$中，所以低于最少生成元数的 Fitting 理想都包含于$\mathfrak{m}$。

对于$j = 0$，这表示$M_{\mathfrak{p}} = 0$当且仅当$\operatorname{Fitt}_0(M) \not\subseteq \mathfrak{p}$。所以$\operatorname{Supp} M = V(\operatorname{Fitt}_0(M))$，它与$V(\operatorname{Ann}(M))$在@thm:lclz-support中给出同一个闭集。这两个理想可以不同：A6 中的@prop:talg-fitting-annihilator只给出$\operatorname{Fitt}_0(M) \subseteq \operatorname{Ann}(M)$。

::: example ex:lclz-fitting (逐素数讨论$\mathbb{Z}$上模的生成元)
设$M$是下列映射的余核：
$$ P = \begin{bmatrix} 2 & 4 & 0 \\ 2 & 14 & 10 \end{bmatrix} , $$
一个有两个生成元、三个关系的模。$2 \times 2$的初等子式是$20$、$20$和$40$，所以$\operatorname{Fitt}_0(M) = (20)$。矩阵的元素给出$\operatorname{Fitt}_1(M) = (2)$。由于$\operatorname{Fitt}_2(M) = \mathbb{Z}$，模$M_{(p)}$在$p = 2$处需要$2$个生成元，在$p = 5$处需要 1 个生成元，其余素数处则不需要。事实上$M \cong \mathbb{Z}/2 \oplus \mathbb{Z}/10$，其中$\operatorname{Ann}(M) = (10)$。模$2$时矩阵为$0$，模$5$时其秩为$1$。函数`Generators`在`examples/A7/localize/`中计算$n - \operatorname{rank}\bar P$，其测试验证这些数值（@fig:lclz-nakayama）。
:::

::: figure fig:lclz-nakayama {fig=a7-lclz-nakayama width=0.9}
$M_{(p)}$的生成元个数为@ex:lclz-fitting模的每个素因子对应一个点。在$2$上需要两个生成元，对应$V(\operatorname{Fitt}_1)$的点。在$5$上需要一个生成元，对应$V(\operatorname{Fitt}_0)$的另一个点。其余地方均不需要生成元。
:::

Fitting 理想也说明了理想在某一点可能需要更多的生成元。设$A = k[x, y]$，$M = \mathfrak{m} = (x, y)$。生成元$x$和$y$满足关系$y \cdot x - x \cdot y = 0$，而关系都是$(y, -x)$的倍数，因为$k[x, y]$是唯一分解整环。所以$\operatorname{Fitt}_0(\mathfrak{m}) = 0$和$\operatorname{Fitt}_1(\mathfrak{m}) = (x, y)$。由@prop:lclz-fitting-generators可知，$\mathfrak{m}_{\mathfrak{p}}$在每个素理想$\mathfrak{p} \neq \mathfrak{m}$处都由一个元素生成，但在$\mathfrak{m}$处需要 2 个。它永远不为$0$，因为$\operatorname{Fitt}_0 = 0$包含于每个素理想中。

Nakayama 引理也用于计算张量积的支撑。

::: corollary cor:lclz-support-tensor (张量积的支撑)
对于有限生成的$A$-模$M$和$N$，$\operatorname{Supp}(M \otimes_A N) = \operatorname{Supp} M \cap \operatorname{Supp} N$。
:::

::: proof
由 A6，@thm:injf-localization-tensor，$(M \otimes_A N)_{\mathfrak{p}} \cong M_{\mathfrak{p}} \otimes_{A_{\mathfrak{p}}} N_{\mathfrak{p}}$。令$k = k(\mathfrak{p})$。与$k$作张量积，并利用张量积的结合律，得到$(M_{\mathfrak{p}} \otimes_{A_{\mathfrak{p}}} k) \otimes_k (N_{\mathfrak{p}} \otimes_{A_{\mathfrak{p}}} k)$，这是两个向量空间的张量积。它非零当且仅当两个因子都非零。由@prop:lclz-generators，一个因子为$0$当且仅当该模在$\mathfrak{p}$处为$0$；同样的结论也适用于$M_{\mathfrak{p}} \otimes N_{\mathfrak{p}}$，因为它是有限生成的。
:::

::: lean cor:lclz-support-tensor
:::

例如$\mathbb{Z}/4 \otimes \mathbb{Z}/6 \cong \mathbb{Z}/2$，其支撑为$\{(2)\} = V(4) \cap V(6)$。没有有限生成则结论不成立：$\mathbb{Q} \otimes \mathbb{Z}/2 = 0$，虽然两个支撑都包含$(2)$。

同样的计数证明了本章的最后一个事实。局部环上的有限生成射影模是自由模（A6，@prop:jrad-local-free）。所以对于有限生成射影$A$-模$P$，每个$P_{\mathfrak{p}}$都是秩为$\dim_{k(\mathfrak{p})} P \otimes_A k(\mathfrak{p})$的自由模。射影模是局部自由的，而@sec:lclz-local中的陷阱说明局部自由未必自由。

::: pitfall
一个模可能在每个素理想处只需要$j$个生成元，但整体上需要多于$j$个。$\mathbb{Z}[\sqrt{-5}]$中的理想$(2, 1 + \sqrt{-5})$在每个素理想处都由一个元素生成（见@sec:lclz-local中的陷阱），但它不是主理想。所以局部计数只给出模的生成元个数的下界。
:::

::: check chk:lclz-nakayama
1. 设$M = \mathbb{Z}/4 \oplus \mathbb{Z}/6$。求$M_{(2)}$、$M_{(3)}$和$M_{(5)}$的最少生成元个数。
2. 求$M = \mathbb{Z}/4 \oplus \mathbb{Z}/6$的$\operatorname{Fitt}_0$和$\operatorname{Fitt}_1$，并与第 1 部分比较。
3. 设$\mathfrak{m} = (x, y)$在$A = k[x, y]$中。$\mathfrak{m}A_{\mathfrak{m}}$需要多少个生成元？
:::
